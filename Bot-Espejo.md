### Dificultad: 
Fácil

---

### Descripción: 
Bot que intenta **espejar los movimientos del rival**
El bot intenta reflejar **simétricamente** los movimientos de su oponente en el tablero. 
Si encuentra una celda rival que aún no esté espejada, la espeja. Si **todas las fichas rivales ya están espejadas** o no hay celdas disponibles para espejar, realiza un **movimiento aleatorio**.

---

### **Estrategia:**
1. Busca las fichas del rival
2. Calcula las coordenadas espejadas de cada ficha rival
3. Coloca fichas en las posiciones espejadas que estén disponibles
4. Fallback: movimiento aleatorio si no hay espejo posible