# Optimización de Portafolios de Inversión mediante Condiciones KKT: SLSQP vs. Punto Interior (`trust-constr`)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Juan-Vergara/proyecto-optimizacion-kkt/blob/main/proyecto_markowitz_kkt.ipynb)

**Proyecto Final — Optimización (Unidad 7: Multiplicadores de Lagrange y Condiciones KKT)**  
Facultad de Ingeniería · Universidad Nacional de Colombia · Sede Bogotá · 2026

### Integrantes
- Sergio Andrés Pérez González
- Guillermo Alberto Correa Cubillos
- Jeisson Duván Bareño Ruiz
- Juan Luis Vergara Novoa

---

## Descripción
Este repositorio contiene el código reproducible, los datos históricos congelados del índice **S&P 500 (2022–2024)**, las tablas de resultados, las figuras vectoriales y las fuentes LaTeX del artículo en formato IEEE.

El estudio formula el modelo cuadrático convexo de Markowitz con restricciones prácticas de mercado (presupuesto completo $\sum w_i = 1$, retorno mínimo $\mathbf{r}^\top \mathbf{w} \ge R_{\min}$, prohibición de ventas en corto $w_i \ge 0$ y tope de concentración $w_i \le w_{\max}$), contrasta la solución analítica por multiplicadores de Lagrange (Merton, 1972) frente a la solución KKT, compara **SLSQP** contra **Punto Interior (`trust-constr`)** en `scipy.optimize.minimize` al escalar de $n=10$ a $n=100$ activos, y realiza un análisis de sensibilidad sobre $R_{\min}$ y $w_{\max}$ verificando el teorema de la envolvente mediante los multiplicadores KKT ($\mu_R$ y $\mu_i^+$).

---

## Estructura del repositorio

```text
.
├── proyecto_markowitz_kkt.ipynb    # Notebook autocontenido (ejecutado en Google Colab)
├── datos/
│   └── precios_sp500_2022_2024.csv # 753 días hábiles x 100 acciones líquidas del S&P 500
├── tablas/
│   ├── resumen_resultados.json     # Resumen consolidado de métricas y residuos KKT
│   ├── tabla0_activos_base10.csv
│   ├── tabla0_diagnostico_instancias.csv
│   ├── tabla1a_resumen_base10.csv
│   ├── tabla1b_pesos_y_kkt_base10.csv
│   ├── tabla2_escalamiento_metodos.csv
│   ├── tabla3_robustez_punto_inicial.csv
│   ├── tabla4_sensibilidad_Rmin.csv
│   └── tabla5_sensibilidad_wmax.csv
├── figuras/
│   ├── fig1_datos_base10.{pdf,png}
│   ├── fig2_pesos_y_kkt_base10.{pdf,png}
│   ├── fig3_escalamiento_metodos.{pdf,png}
│   ├── fig4_sensibilidad_Rmin.{pdf,png}
│   └── fig5_sensibilidad_wmax.{pdf,png}
└── articulo/
    ├── main.tex                    # Artículo IEEE (LaTeX, plantilla IEEEtran)
    └── referencias.bib             # 15 referencias verificadas con DOI
```

---

## Reproducibilidad
1. Haga clic en el botón **Open in Colab** arriba (o abra `proyecto_markowitz_kkt.ipynb` en Google Colab / Jupyter).
2. Ejecute **Entorno de ejecución → Ejecutar todo**.
3. El notebook utiliza `datos/precios_sp500_2022_2024.csv` si está presente (o descarga exactamente la misma ventana cerrada `2022-01-01` a `2025-01-01` vía `yfinance`) y regenera todas las tablas y figuras reportadas en el artículo.

## Principales hallazgos numéricos
- **Lagrange puro vs. KKT ($n=10$, $R_{\min}=16{,}08\,\%$, $w_{\max}=20\,\%$):** Lagrange puro alcanza $\sigma^*=14{,}85\,\%$ pero exige venta en corto en `NEE` ($-10{,}91\,\%$) y sobreconcentración en `PG` ($36{,}98\,\%$) y `XOM` ($27{,}51\,\%$). KKT elimina cortos y acota la exposición con $\sigma^*=15{,}45\,\%$ ($+0{,}60$ pp).
- **SLSQP vs. `trust-constr` ($n=10 \to 100$):** Ambos convergen al mismo óptimo global; **SLSQP con gradiente exacto** es $7\times$ más rápido en $n=100$ ($286{,}0\text{ ms}$ vs. $1990{,}5\text{ ms}$), mientras **`trust-constr` con Hessiana exacta y barrera calibrada (`1e-4`)** logra residuos KKT de $\sim 10^{-11}$ y entrega nativamente los multiplicadores duales (`res.v`).
- **Sensibilidad:** Limitar la exposición a $w_{\max}=20\,\%$ eleva el número efectivo de activos $N_{\text{eff}}$ de $4{,}40$ a $6{,}29$ con un aumento de volatilidad de solo $+0{,}32$ pp frente al caso sin tope superior.
