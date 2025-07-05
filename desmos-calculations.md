# 🤖 Desmos Bot Geometry System

This guide lets you build a bot (or any shape) in Desmos that can:

-  Move to a position (N, M)
-  Rotate by an angle R (in degrees)
-  Scale width and length independently with W and L
-  Define shape using simple relative offsets

---

##  Variables and Their Meanings

| Variable | Meaning                                          |
|----------|--------------------------------------------------|
| `N`      | X-position of the shape center                   |
| `M`      | Y-position of the shape center                   |
| `R`      | Rotation angle in **degrees**                    |
| `t`      | Rotation angle in **radians** = `(π / 180) * R`  |
| `W`      | Width (x-direction scale)                        |
| `L`      | Length (y-direction scale)                       |
| `dx`, `dy` | Relative x/y offsets from the shape’s center   |

---

##  General Rotation + Translation Formula

For any relative point `(dx, dy)`, the **absolute position** (x, y) is:

```
x = N + W * dx * cos(t) - L * dy * sin(t)
y = M + W * dx * sin(t) + L * dy * cos(t)
```

without using w and l to scale when changed: 
```
x = N + dx * cos(t) - dy * sin(t)
y = M + dx * sin(t) + dy * cos(t)
```

### calculations for sensor representation:

- box center is calculated  
```plaintext
CenterX = v1 = N - W*cos(t) - 0.5*L*sin(t)  
CenterY = z1 = M - W*sin(t) + 0.5*L*cos(t)
```

- polygon literals are calculated  
```plaintext
U1 = (v1 - 2*sin(t),              z1 + 2*cos(t))
I1 = (v1 + 2*sin(t),              z1 - 2*cos(t))
O1 = (v1 - 2*cos(t) - 2*sin(t),   z1 - 2*sin(t) + 2*cos(t))
P1 = (v1 - 2*cos(t) + 2*sin(t),   z1 - 2*sin(t) - 2*cos(t))
```

- draw polygon  
```plaintext
polygon(U1, I1, P1, O1)
```

