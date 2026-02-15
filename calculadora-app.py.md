# app.py  
  
**import streamlit as st**  
  
**st.set_page_config(**  
**    page_title="calculadora de descuentos **🤑💕🛒**",**  
**    layout="centered"**  
**)**  
  
**st.title("calculadora de descuentos **🤑💕🛒**")**  
**st.title("calculadora de descuentos **🤑💕🛒**")**  
  
**# ===== SIDEBAR (barra de tres rayitas) =====**  
**st.sidebar.header("**⚙️** Configuración")**  
  
**precio = st.sidebar.slider(**  
**precio = st.sidebar.slider(**  
**    "Precio ($)",**  
**    "Precio ($)",**  
**    min_value=0,**  
**    min_value=0,**  
**    max_value=1000,**  
**    max_value=1000,**  
**    value=200,**  
**    step=10**  
**    step=10**  
**    **  
**    **  
**)**  
  
**descuento = st.sidebar.slider(**  
**descuento = st.sidebar.slider(**  
**    "Descuento (%)",**  
**    "Descuento (%)",**  
**    min_value=0,**  
**    min_value=0,**  
**    max_value=100,**  
**    value=20,**  
**    value=20,**  
**    step=5**  
**)**  
**)**  
  
**# ===== CÁLCULOS =====**  
**# ===== CÁLCULOS =====**  
**monto_descuento = precio * descuento / 100**  
**monto_descuento = precio * descuento / 100**  
**precio_final = precio - monto_descuento**  
  
**# ===== RESULTADOS =====**  
**# ===== RESULTADOS =====**  
**st.subheader("**📊** Resultado")**  
  
**st.write(f"**Precio original:** ${precio}")**  
**st.write(f"**Descuento aplicado:** {descuento}%")**  
**st.write(f"**Descuento aplicado:** {descuento}%")**  
**st.write(f"**Monto de descuento:** ${monto_descuento:.2f}")**  
**st.write(f"**Monto de descuento:** ${monto_descuento:.2f}")**  
**st.success(f"**💰** Precio final: ${precio_final:.2f}")**  
