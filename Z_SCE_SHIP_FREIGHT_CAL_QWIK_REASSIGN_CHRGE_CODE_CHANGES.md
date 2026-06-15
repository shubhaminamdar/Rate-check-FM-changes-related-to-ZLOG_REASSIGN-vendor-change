# Reassign Charge Code — Z_SCE_SHIP_FREIGHT_CAL_QWIK

**Function Module:** `Z_SCE_SHIP_FREIGHT_CAL_QWIK`  
**Function Group:** `Z_SCE_GET_ROAD_RATES_QK_FG`  
**System:** RD2 (source verified via SAP MCP)  
**Config Table:** `ZLOG_EXEC_VAR`

## Summary

In the global/premium rate branch (`i_global_flag = abap_true`), replace hardcoded condition types (`YS01`, `YS35`, `YS36`) with a configurable charge code read from `ZLOG_EXEC_VAR`, keyed by `VTTK-SDABW`.

| Req | Description |
|-----|-------------|
| 1 | All logic changes only inside `ELSEIF lw_vttk IS NOT INITIAL AND i_global_flag = abap_true` |
| 2 | Remove all `lc_ys01` logic from the global-flag branch |
| 3 | Read `VTTK-SDABW` using FM input `I_TKNUM` as `TKNUM` |
| 4 | Read `ZLOG_EXEC_VAR` where `NAME = ZSCM_REASSIGN_CHRGE_CODE`, `REMARKS = VTTK-SDABW` (if not initial), `ACTIVE = X`; get `ERRORMSG` |
| 5 | Use `ZLOG_EXEC_VAR-ERRORMSG` as `KSCHL` instead of hardcoded `lc_ys35` and `lc_ys36` |

## Current State (RD2)

In the `i_global_flag = abap_true` branch (lines ~2589–2878), the FM currently:

1. Fetches condition types **YS01**, **YS36**, and **YS35**
2. Tries **YS35** rates first
3. Falls back only if **YS01** basic freight exists, then tries **YS36** premium rates

`lty_vttk` does **not** include `SDABW`. Parameter `ZSCM_REASSIGN_CHRGE_CODE` is **not** yet configured in `ZLOG_EXEC_VAR` on RD2.

> **Scope:** `lc_ys01`, `lc_ys35`, and `lc_ys36` constants remain in the FM for other branches (`i_global_flag = abap_false`, depot logic). Only remove their use inside the `abap_true` block.

## Prerequisite — Configuration (Basis / SM30)

Create and maintain entries in `ZLOG_EXEC_VAR` for parameter `ZSCM_REASSIGN_CHRGE_CODE`:

| NAME | NUMB | REMARKS | ERRORMSG | ACTIVE |
|------|------|---------|----------|--------|
| `ZSCM_REASSIGN_CHRGE_CODE` | 0001 | `PTPK` | `YS35` | X |
| `ZSCM_REASSIGN_CHRGE_CODE` | 0002 | `PREM` | `YS36` | X |

- **REMARKS** — `VTTK-SDABW` value (e.g. `PTPK`, `PREM`)
- **ERRORMSG** — condition type (`KSCHL`) to use instead of hardcoded `YS35` / `YS36`

## Objects to Change

| ID | Location | Change |
|----|----------|--------|
| CH-FC01 | CONSTANTS section | Add `lc_reassign_chrge_code` |
| CH-FC02 | `i_global_flag = abap_true` block | Read `VTTK-SDABW` and `ZLOG_EXEC_VAR-ERRORMSG` |
| CH-FC03 | `i_global_flag = abap_true` block | Remove all `lc_ys01` references |
| CH-FC04 | `i_global_flag = abap_true` block | Replace `lc_ys35` / `lc_ys36` with `lv_charge_kschl` |
| CH-FC05 | `i_global_flag = abap_true` block | Simplify fallback (remove YS01 prerequisite) |

---

## Change 1 — Add Constant

In the **CONSTANTS** section, add:

```abap
lc_reassign_chrge_code TYPE rvari_vnam VALUE 'ZSCM_REASSIGN_CHRGE_CODE'.
```

---

## Change 2 — Read VTTK-SDABW and ZLOG_EXEC_VAR

Add local variables inside the existing `DATA` block of the `i_global_flag = abap_true` branch:

```abap
DATA: lv_sdabw        TYPE sdabw,
      lv_charge_kschl TYPE kschl.
```

Insert **before** `lw_cont_type = i_contract_type`:

```abap
"--- Req 3 & 4: Get SDABW from VTTK and charge code from ZLOG_EXEC_VAR
CLEAR: lv_sdabw, lv_charge_kschl.

SELECT SINGLE sdabw
  FROM vttk CLIENT SPECIFIED
  INTO lv_sdabw
  WHERE mandt = sy-mandt
    AND tknum = i_tknum.

IF lv_sdabw IS NOT INITIAL.
  SELECT SINGLE errormsg
    FROM zlog_exec_var CLIENT SPECIFIED
    INTO lv_charge_kschl
    WHERE mandt  = sy-mandt
      AND name   = lc_reassign_chrge_code
      AND remarks = lv_sdabw
      AND active = abap_true.
ENDIF.

IF lv_charge_kschl IS INITIAL.
  RETURN.  " No config mapping for this SDABW — no rate fetch
ENDIF.
```

---

## Change 3 — Remove All `lc_ys01` Logic in Global-Flag Branch

| Location | Action |
|----------|--------|
| `lw_cond_type-kschl = lc_ys01` + `APPEND` | **Delete** |
| `lw_field_val-chargehead = lc_ys01` | **Delete** |
| `lt_ded_cond_rec_fin` block with `lc_ys01` (lines ~2787–2828) | **Delete entire block** |
| `IF lv_freight_amt IS INITIAL. RETURN.` (YS01 prerequisite) | **Delete** |

---

## Change 4 — Replace `lc_ys35` / `lc_ys36` with `lv_charge_kschl`

### Condition type build

Replace:

```abap
lw_cond_type-kschl = lc_ys36.
APPEND lw_cond_type TO lt_cond_type.
CLEAR : lw_cond_type.

lw_cond_type-kschl = lc_ys35.
APPEND lw_cond_type TO lt_cond_type.
CLEAR : lw_cond_type.
```

With:

```abap
lw_cond_type-kschl = lv_charge_kschl.
APPEND lw_cond_type TO lt_cond_type.
CLEAR : lw_cond_type.
```

> One `APPEND` is sufficient if both former types map to the same config value.

### Field values for ORIGIN

Replace `lc_ys35` and `lc_ys36` in `lw_field_val-chargehead` with `lv_charge_kschl` (one entry if same KSCHL).

### Rate filtering / fallback references

| Current | Replace with |
|---------|----------------|
| `DELETE lt_ded_cond_rec_t WHERE field1 <> lc_ys35` | `DELETE lt_ded_cond_rec_t WHERE field1 <> lv_charge_kschl` |
| `DELETE lt_ded_cond_rec_f WHERE field1 = lc_ys35` | `DELETE lt_ded_cond_rec_f WHERE field1 = lv_charge_kschl` |
| `DELETE lt_ded_cond_rec_f WHERE field1 <> lc_ys36` | `DELETE lt_ded_cond_rec_f WHERE field1 <> lv_charge_kschl` |
| `READ TABLE ... WITH KEY field1 = lc_ys36` | `READ TABLE ... WITH KEY field1 = lv_charge_kschl` |

---

## Change 5 — Simplified Fallback Block

After removing the YS01 prerequisite, the fallback section becomes:

```abap
IF e_freight_amt IS INITIAL.

  LOOP AT lt_ded_cond_rec INTO lw_ded_cond_rec.
  " ... existing filter conditions unchanged ...
    APPEND lw_ded_cond_rec TO lt_ded_cond_rec_f.
  ENDLOOP.

  DELETE lt_ded_cond_rec_f WHERE field1 <> lv_charge_kschl.
  READ TABLE lt_ded_cond_rec_f TRANSPORTING NO FIELDS
    WITH KEY field1 = lv_charge_kschl.
  IF sy-subrc = 0.
    SORT lt_ded_cond_rec_f BY field7 ASCENDING.
    READ TABLE lt_ded_cond_rec_f INTO lw_ded_cond_rec
      WITH KEY field8 = lw_vttk-tdlnr.
    IF sy-subrc <> 0.
      READ TABLE lt_ded_cond_rec_f INTO lw_ded_cond_rec INDEX 1.
    ENDIF.
    " ... existing e_freight_amt / scale_val logic unchanged ...
  ENDIF.

ENDIF.
```

The old two-step **YS35 → YS01 check → YS36** path collapses into a single configurable charge type.

---

## Requirement Mapping

| Req | Implementation |
|-----|----------------|
| 1 | All changes only inside `ELSEIF lw_vttk IS NOT INITIAL AND i_global_flag = abap_true` |
| 2 | Remove every `lc_ys01` reference in that block |
| 3 | `SELECT SINGLE sdabw FROM vttk WHERE tknum = i_tknum` |
| 4 | `SELECT SINGLE errormsg FROM zlog_exec_var WHERE name = ZSCM_REASSIGN_CHRGE_CODE AND remarks = sdabw AND active = X` |
| 5 | Use `lv_charge_kschl` (= `ERRORMSG`) instead of `lc_ys35` / `lc_ys36` |

## Out of Scope

No changes required in calling programs (e.g. `Z_SCM_VENDOR_SAVE_REASSIGN`) if they already pass `i_global_flag = abap_true` and `i_tknum` for R15/R18 flows.
