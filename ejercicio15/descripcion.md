## 2. ACCESO

| Propósito | T-Code | Ruta SAP Menu |
|---|---|---|
| **Adquisición no integrada (contrapartida automática)** | `ABZON` | Accounting → Financial Accounting → Fixed Assets → Posting → Acquisition → External Acquisition → With Automatic Offsetting Entry |
| **Asset Explorer (valores del activo)** | `AW01N` | Accounting → Financial Accounting → Fixed Assets → Asset → Asset Explorer |
| **Reversión de documentos AA** | `AB08` | Accounting → Financial Accounting → Fixed Assets → Posting → Reverse → Asset Accounting Document |
| **Display Asset Master** | `AS03` | Accounting → Financial Accounting → Fixed Assets → Asset → Display |

> ⚠️ **Nota crítica:** La solución oficial usa transacción `ABZOL` (Fiori-specific).
> En SAP GUI clásico la transacción equivalente es **`ABZON`**.
> Ambas acceden al mismo motor de posting, pero `ABZON` es la transacción nativa de SAP GUI.

---

## 3. PASOS

### Paso 1 — Navegar al menú de adquisición con contrapartida automática

En el SAP Menu, expandir: **Accounting → Financial Accounting → Fixed Assets → Posting → Acquisition → External Acquisition** y seleccionar **Acquis. w/Autom. Offsetting Entry** (equivale a ejecutar `ABZON`).

![Paso 1 - Navegación en el menú SAP](1.png)

---

### Paso 2 — Ingresar los datos de la transacción de activo

En la pantalla **Enter Asset Transaction: Acquis. w/Autom. Offsetting Entry**:

- **Company Code:** `TA11`
- **Existing Asset:** seleccionar el activo (ej. `500000` — Forklift 1 Group 11)
- **Document Date / Posting Date:** `22.05.2026`
- **Amount Posted:** `1000` EUR

Hacer clic en **Master Data** para confirmar el activo seleccionado en el panel derecho.

![Paso 2 - Ingreso de datos de la transacción](2.png)

---

### Paso 3 — Verificar los line items y moneda de contabilización

Ir a la pestaña **Line Items** para revisar las posiciones contables generadas. El sistema muestra:

- Línea de débito en cuenta de activo (`16014000 - Cmog Asset Acquisit`) por **1.000,00 EUR**
- Contrapartida automática en cuenta de compensación

Verificar que la **Display Currency** sea `00: EUR - Company code currency` (moneda de la sociedad).

![Paso 3 - Revisión de line items y moneda](3.png)

---

### Paso 4 — Contabilizar y confirmar los mensajes del documento

Al grabar (`Ctrl+S` o ícono de guardar), el sistema muestra el diálogo **Document lines: Display messages** confirmando la contabilización exitosa en ambos principios contables:

- `Asset transaction was posted with document no. TA11 0100000000 in acctg princ. IFRS`
- `Asset transaction was posted with document no. TA11 7000000000 in acctg princ. LG`

![Paso 4 - Confirmación de contabilización del documento](4.png)

---

### Paso 5 — Verificar el activo en Asset Explorer (`AW01N`)

Ejecutar `AW01N` e ingresar:

- **Company Code:** `TA11`
- **Asset:** `500000` (Forklift 1 Group II)
- **Fiscal Year:** `2026`

En la pestaña **Planned values** → **IFRS in local currency**, confirmar que:

- **Acquisition value:** `1.000,00 EUR`
- En la sección **Transactions** aparece la línea con fecha `22.05.2026`, importe `1.000,00`, tipo **External asset acquisition**

![Paso 5 - Verificación del activo en Asset Explorer](5.png)
