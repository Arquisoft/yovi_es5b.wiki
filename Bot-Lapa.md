### **Dificultad**: 
Media

---

### **Descripción**: 
Bot que **crece pegado al rival**
El bot siempre intenta colocar sus fichas **adyacentes a fichas del oponente**. Prioriza las fichas rivales que tengan menos fichas suyas alrededor (es decir, primero ataca fichas rivales aisladas).

---

### **Estrategia:**
1. Recorre todas las fichas del rival
2. Calcula un peso para cada ficha rival (base de 1000 puntos y resta 50 puntos por cada ficha propia adyacente)
3. Selecciona la ficha rival con mayor peso
4. Coloca una ficha adyacente a esa ficha rival
5. Fallback: movimiento aleatorio si no hay celdas adyacentes libres