### Dificultad: 
Avanzada

---

### Descripción: 
Bot estratégico con **sistema de prioridades** y **reparación de puentes**
Agente altamente sofisticado que aplica una **estrategia jerárquica** con múltiples capas de toma de decisiones. Está diseñado para dominar la topología del tablero mediante el control de conexiones indirectas y la prevención activa de la victoria del rival.

---

### **Estrategia:**
1. **Victoria inmediata**: Si existe un movimiento ganador en el turno actual, lo detecta y lo ejecuta de forma prioritaria.
2. **Bloqueo defensivo**: Analiza si el rival tiene posibilidad de ganar en su siguiente movimiento; de ser así, bloquea dicha celda inmediatamente.
3. **Reparación de puentes**: Gestiona conexiones indirectas (distancia 2) mediante dos estados operativos:
   * **Modo saltos**: Mientras el bot no ha alcanzado las 3 paredes del tablero, realiza saltos estratégicos hacia ellas para expandir su red.
   * **Modo relleno**: Una vez contactadas las paredes, se dedica a completar y asegurar los puentes que hayan sido cortados por el oponente.

---

### **Conceptos Técnicos y Desempate:**
* **Gestión de Puentes**: Distingue entre **Puente fuerte** (2 caminos libres) y **Puente cortado** (1 solo camino libre) para priorizar reparaciones.
* **Métrica de centralidad**: En situaciones de igualdad táctica, el bot siempre favorece las celdas más cercanas al centro del tablero.