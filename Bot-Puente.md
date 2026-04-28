### **Dificultad**: 
Avanzada

---

### **Descripción**: 
Bot estratégico con sistema de prioridades y reparación de puentes
Bot muy sofisticado que aplica una estrategia jerárquica con múltiples capas de toma de decisiones.

---

### **Estrategia:**
1. **Victoria inmediata**: Si existe un movimiento ganador, lo ejecuta
2. **Bloqueo defensivo**: Si el rival puede ganar en el siguiente turno, bloquea ese movimiento
3. **Reparación de puentes**: El bot construye y repara puentes (conexiones indirectas a distancia 2 con celdas intermedias)
   * **Modo saltos**: Mientras no toca las 3 paredes, realiza saltos hacia ellas
   * **Modo relleno**: Después de tocar las 3 paredes, rellena los puentes cortados

---

### **Conceptos técnicos:**
**Puente fuerte:** 2 caminos libres entre dos fichas a distancia 2
**Puente cortado:** 1 camino libre entre dos fichas a distancia 2
**Métrica de centralidad:** Desempata movimientos favoreciendo celdas más centradas
**Modo lax_repair:** Variante que no prioriza tanto la reparación de puentes

---

### **Heurísticas de desempate:**
Selecciona celdas más centrales
En empate, elige la celda con índice más bajo para estabilidad