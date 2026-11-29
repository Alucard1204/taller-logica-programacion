# Tablas de verdad

*V = Verdadero, F = Falso.*

## 1. ¬(p ∧ q)

| p | q | p ∧ q | ¬(p ∧ q) |
| --- | --- | --- | --- |
| V | V | V | F |
| V | F | F | V |
| F | V | F | V |
| F | F | F | V |

## 2. (p ∨ q) ∧ ¬r

| p | q | r | p ∨ q | ¬r | (p ∨ q) ∧ ¬r |
| --- | --- | --- | --- | --- | --- |
| V | V | V | V | F | F |
| V | V | F | V | V | V |
| V | F | V | V | F | F |
| V | F | F | V | V | V |
| F | V | V | V | F | F |
| F | V | F | V | V | V |
| F | F | V | F | F | F |
| F | F | F | F | V | F |

## 3. (p ∧ ¬q) ⟶ r

| p | q | r | ¬q | p ∧ ¬q | (p ∧ ¬q) ⟶ r |
| --- | --- | --- | --- | --- | --- |
| V | V | V | F | F | V |
| V | V | F | F | F | V |
| V | F | V | V | V | V |
| V | F | F | V | V | F |
| F | V | V | F | F | V |
| F | V | F | F | F | V |
| F | F | V | V | F | V |
| F | F | F | V | F | V |

## 4. (p ∨ q) ⇔ ¬r

| p | q | r | p ∨ q | ¬r | (p ∨ q) ⇔ ¬r |
| --- | --- | --- | --- | --- | --- |
| V | V | V | V | F | V |
| V | V | F | V | V | F |
| V | F | V | V | F | V |
| V | F | F | V | V | F |
| F | V | V | V | F | V |
| F | V | F | V | V | F |
| F | F | V | F | F | F |
| F | F | F | F | V | V |

## 5. ¬(p ⟶ q)

| p | q | p ⟶ q | ¬(p ⟶ q) |
| --- | --- | --- | --- |
| V | V | V | F |
| V | F | F | V |
| F | V | V | F |
| F | F | V | F |

## 6. (p ∧ q) ⟶ (r ∨ s)

| p | q | r | s | p ∧ q | r ∨ s | (p ∧ q) ⟶ (r ∨ s) |
| --- | --- | --- | --- | --- | --- | --- |
| V | V | V | V | V | V | V |
| V | V | V | F | V | V | V |
| V | V | F | V | V | V | V |
| V | V | F | F | V | F | F |
| V | F | V | V | F | V | V |
| V | F | V | F | F | V | V |
| V | F | F | V | F | V | V |
| V | F | F | F | F | F | V |
| F | V | V | V | F | V | V |
| F | V | V | F | F | V | V |
| F | V | F | V | F | V | V |
| F | V | F | F | F | F | V |
| F | F | V | V | F | V | V |
| F | F | V | F | F | V | V |
| F | F | F | V | F | V | V |
| F | F | F | F | F | F | V |

## 7. (p ∨ q) ∧ (¬r ∨ s)

| p | q | r | s | p ∨ q | ¬r | ¬r ∨ s | (p ∨ q) ∧ (¬r ∨ s) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| V | V | V | V | V | F | V | V |
| V | V | V | F | V | F | F | F |
| V | V | F | V | V | V | V | V |
| V | V | F | F | V | V | V | V |
| V | F | V | V | V | F | V | V |
| V | F | V | F | V | F | F | F |
| V | F | F | V | V | V | V | V |
| V | F | F | F | V | V | V | V |
| F | V | V | V | V | F | V | V |
| F | V | V | F | V | F | F | F |
| F | V | F | V | V | V | V | V |
| F | V | F | F | V | V | V | V |
| F | F | V | V | F | F | V | F |
| F | F | V | F | F | F | F | F |
| F | F | F | V | F | V | V | F |
| F | F | F | F | F | V | V | F |

## 8. ¬(p ∧ (q ∨ r))

| p | q | r | q ∨ r | p ∧ (q ∨ r) | ¬(p ∧ (q ∨ r)) |
| --- | --- | --- | --- | --- | --- |
| V | V | V | V | V | F |
| V | V | F | V | V | F |
| V | F | V | V | V | F |
| V | F | F | F | F | V |
| F | V | V | V | F | V |
| F | V | F | V | F | V |
| F | F | V | V | F | V |
| F | F | F | F | F | V |

## 9. (p ⟶ q) ∧ (r ⟶ s) ⟶ (p ∨ r) ⟶ (q ∨ s)

| p | q | r | s | p ⟶ q | r ⟶ s | (p ⟶ q) ∧ (r ⟶ s) | p ∨ r | q ∨ s | (p ∨ r) ⟶ (q ∨ s) | (p ⟶ q) ∧ (r ⟶ s) ⟶ [(p ∨ r) ⟶ (q ∨ s)] |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| V | V | V | V | V | V | V | V | V | V | V |
| V | V | V | F | V | F | F | V | V | V | V |
| V | V | F | V | V | V | V | V | V | V | V |
| V | V | F | F | V | V | V | V | V | V | V |
| V | F | V | V | F | V | F | V | V | V | V |
| V | F | V | F | F | F | F | V | F | F | V |
| V | F | F | V | F | V | F | V | V | V | V |
| V | F | F | F | F | V | F | V | F | F | V |
| F | V | V | V | V | V | V | V | V | V | V |
| F | V | V | F | V | F | F | V | V | V | V |
| F | V | F | V | V | V | V | F | V | V | V |
| F | V | F | F | V | V | V | F | V | V | V |
| F | F | V | V | V | V | V | V | V | V | V |
| F | F | V | F | V | F | F | V | F | F | V |
| F | F | F | V | V | V | V | F | V | V | V |
| F | F | F | F | V | V | V | F | F | V | V |

**TAUTOLOGIA**

## 10. ¬(p ∧ (¬q ∨ r)) ⇔ (¬p ∨ s) ∧ t

| p | q | r | s | t | ¬q | ¬q ∨ r | p ∧ (¬q ∨ r) | ¬(p ∧ (¬q ∨ r)) | ¬p | ¬p ∨ s | (¬p ∨ s) ∧ t | ¬(p ∧ (¬q ∨ r)) ⇔ (¬p ∨ s) ∧ t |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| V | V | V | V | V | F | V | V | F | F | V | V | V |
| V | V | V | V | F | F | V | V | F | F | V | F | F |
| V | V | V | F | V | F | V | V | F | F | F | F | F |
| V | V | V | F | F | F | V | V | F | F | F | F | F |
| V | V | F | V | V | F | F | F | V | F | V | V | F |
| V | V | F | V | F | F | F | F | V | F | V | F | V |
| V | V | F | F | V | F | F | F | V | F | F | F | V |
| V | V | F | F | F | F | F | F | V | F | F | F | V |
| V | F | V | V | V | V | V | V | F | F | V | V | V |
| V | F | V | V | F | V | V | V | F | F | V | F | F |
| V | F | V | F | V | V | V | V | F | F | F | F | F |
| V | F | V | F | F | V | V | V | F | F | F | F | F |
| V | F | F | V | V | V | V | V | F | F | V | V | V |
| V | F | F | V | F | V | V | V | F | F | V | F | F |
| V | F | F | F | V | V | V | V | F | F | F | F | F |
| V | F | F | F | F | V | V | V | F | F | F | F | F |
| F | V | V | V | V | F | V | F | V | V | V | V | F |
| F | V | V | V | F | F | V | F | V | V | V | F | V |
| F | V | V | F | V | F | V | F | V | V | V | V | F |
| F | V | V | F | F | F | V | F | V | V | V | F | V |
| F | V | F | V | V | F | F | F | V | V | V | V | F |
| F | V | F | V | F | F | F | F | V | V | V | F | V |
| F | V | F | F | V | F | F | F | V | V | V | V | F |
| F | V | F | F | F | F | F | F | V | V | V | F | V |
| F | F | V | V | V | V | V | F | V | V | V | V | F |
| F | F | V | V | F | V | V | F | V | V | V | F | V |
| F | F | V | F | V | V | V | F | V | V | V | V | F |
| F | F | V | F | F | V | V | F | V | V | V | F | V |
| F | F | F | V | V | V | V | F | V | V | V | V | F |
| F | F | F | V | F | V | V | F | V | V | V | F | V |
| F | F | F | F | V | V | V | F | V | V | V | V | F |
| F | F | F | F | F | V | V | F | V | V | V | F | V |

## 11. (p ∧ q) ∨ (r ∧ s)

| p | q | r | s | p ∧ q | r ∧ s | (p ∧ q) ∨ (r ∧ s) |
| --- | --- | --- | --- | --- | --- | --- |
| V | V | V | V | V | V | V |
| V | V | V | F | V | F | V |
| V | V | F | V | V | F | V |
| V | V | F | F | V | F | V |
| V | F | V | V | F | V | V |
| V | F | V | F | F | F | F |
| V | F | F | V | F | F | F |
| V | F | F | F | F | F | F |
| F | V | V | V | F | V | V |
| F | V | V | F | F | F | F |
| F | V | F | V | F | F | F |
| F | V | F | F | F | F | F |
| F | F | V | V | F | V | V |
| F | F | V | F | F | F | F |
| F | F | F | V | F | F | F |
| F | F | F | F | F | F | F |

## 12. ¬(p ∨ q) ∧ (r ∨ s)

| p | q | r | s | p ∨ q | ¬(p ∨ q) | r ∨ s | ¬(p ∨ q) ∧ (r ∨ s) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| V | V | V | V | V | F | V | F |
| V | V | V | F | V | F | V | F |
| V | V | F | V | V | F | V | F |
| V | V | F | F | V | F | F | F |
| V | F | V | V | V | F | V | F |
| V | F | V | F | V | F | V | F |
| V | F | F | V | V | F | V | F |
| V | F | F | F | V | F | F | F |
| F | V | V | V | V | F | V | F |
| F | V | V | F | V | F | V | F |
| F | V | F | V | V | F | V | F |
| F | V | F | F | V | F | F | F |
| F | F | V | V | F | V | V | V |
| F | F | V | F | F | V | V | V |
| F | F | F | V | F | V | V | V |
| F | F | F | F | F | V | F | F |

## 13. (p ⟶ q) ⇔ (¬r ∨ s)

| p | q | r | s | p ⟶ q | ¬r | ¬r ∨ s | (p ⟶ q) ⇔ (¬r ∨ s) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| V | V | V | V | V | F | V | F |
| V | V | V | F | V | F | F | V |
| V | V | F | V | V | V | V | F |
| V | V | F | F | V | V | V | F |
| V | F | V | V | F | F | V | V |
| V | F | V | F | F | F | F | F |
| V | F | F | V | F | V | V | V |
| V | F | F | F | F | V | V | V |
| F | V | V | V | V | F | V | F |
| F | V | V | F | V | F | F | V |
| F | V | F | V | V | V | V | F |
| F | V | F | F | V | V | V | F |
| F | F | V | V | V | F | V | F |
| F | F | V | F | V | F | F | V |
| F | F | F | V | V | V | V | F |
| F | F | F | F | V | V | V | F |

## 14. (p ∧ q) ⟶ ¬r

| p | q | r | p ∧ q | ¬r | (p ∧ q) ⟶ ¬r |
| --- | --- | --- | --- | --- | --- |
| V | V | V | V | F | F |
| V | V | F | V | V | V |
| V | F | V | F | F | V |
| V | F | F | F | V | V |
| F | V | V | F | F | V |
| F | V | F | F | V | V |
| F | F | V | F | F | V |
| F | F | F | F | V | V |

## 15. ¬(p ∨ (q ∧ r))

| p | q | r | q ∧ r | p ∨ (q ∧ r) | ¬(p ∨ (q ∧ r)) |
| --- | --- | --- | --- | --- | --- |
| V | V | V | V | V | F |
| V | V | F | F | V | F |
| V | F | V | F | V | F |
| V | F | F | F | V | F |
| F | V | V | V | V | F |
| F | V | F | F | F | V |
| F | F | V | F | F | V |
| F | F | F | F | F | V |

## 16. (p ∧ q) ⇔ (r ∨ ¬s)

| p | q | r | s | p ∧ q | ¬s | r ∨ ¬s | (p ∧ q) ⇔ (r ∨ ¬s) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| V | V | V | V | V | F | V | F |
| V | V | V | F | V | V | V | F |
| V | V | F | V | V | F | F | V |
| V | V | F | F | V | V | V | F |
| V | F | V | V | F | F | V | V |
| V | F | V | F | F | V | V | V |
| V | F | F | V | F | F | F | F |
| V | F | F | F | F | V | V | V |
| F | V | V | V | F | F | V | V |
| F | V | V | F | F | V | V | V |
| F | V | F | V | F | F | F | F |
| F | V | F | F | F | V | V | V |
| F | F | V | V | F | F | V | V |
| F | F | V | F | F | V | V | V |
| F | F | F | V | F | F | F | F |
| F | F | F | F | F | V | V | V |

## 17. (p ∨ q) ∧ (¬r ∧ s)

| p | q | r | s | p ∨ q | ¬r | ¬r ∧ s | (p ∨ q) ∧ (¬r ∧ s) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| V | V | V | V | V | F | F | F |
| V | V | V | F | V | F | F | F |
| V | V | F | V | V | V | V | V |
| V | V | F | F | V | V | F | F |
| V | F | V | V | V | F | F | F |
| V | F | V | F | V | F | F | F |
| V | F | F | V | V | V | V | V |
| V | F | F | F | V | V | F | F |
| F | V | V | V | V | F | F | F |
| F | V | V | F | V | F | F | F |
| F | V | F | V | V | V | V | V |
| F | V | F | F | V | V | F | F |
| F | F | V | V | F | F | F | F |
| F | F | V | F | F | F | F | F |
| F | F | F | V | F | V | V | F |
| F | F | F | F | F | V | F | F |

## 18. ¬(p ∧ ¬(q ∨ r))

| p | q | r | q ∨ r | ¬(q ∨ r) | p ∧ ¬(q ∨ r) | ¬(p ∧ ¬(q ∨ r)) |
| --- | --- | --- | --- | --- | --- | --- |
| V | V | V | V | F | F | V |
| V | V | F | V | F | F | V |
| V | F | V | V | F | F | V |
| V | F | F | F | V | V | F |
| F | V | V | V | F | F | V |
| F | V | F | V | F | F | V |
| F | F | V | V | F | F | V |
| F | F | F | F | V | F | V |

## 19. (p ⟶ q) ∧ (r ⟶ s) ⟶ ¬(p ∨ r) ∨ (q ∨ s)

| p | q | r | s | p ⟶ q | r ⟶ s | (p ⟶ q) ∧ (r ⟶ s) | p ∨ r | ¬(p ∨ r) | q ∨ s | ¬(p ∨ r) ∨ (q ∨ s) | (p ⟶ q) ∧ (r ⟶ s) ⟶ [¬(p ∨ r) ∨ (q ∨ s)] |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| V | V | V | V | V | V | V | V | F | V | V | V |
| V | V | V | F | V | F | F | V | F | V | V | V |
| V | V | F | V | V | V | V | V | F | V | V | V |
| V | V | F | F | V | V | V | V | F | V | V | V |
| V | F | V | V | F | V | F | V | F | V | V | V |
| V | F | V | F | F | F | F | V | F | F | F | V |
| V | F | F | V | F | V | F | V | F | V | V | V |
| V | F | F | F | F | V | F | V | F | F | F | V |
| F | V | V | V | V | V | V | V | F | V | V | V |
| F | V | V | F | V | F | F | V | F | V | V | V |
| F | V | F | V | V | V | V | F | V | V | V | V |
| F | V | F | F | V | V | V | F | V | V | V | V |
| F | F | V | V | V | V | V | V | F | V | V | V |
| F | F | V | F | V | F | F | V | F | F | F | V |
| F | F | F | V | V | V | V | F | V | V | V | V |
| F | F | F | F | V | V | V | F | V | F | V | V |

**TAUTOLOGIA**

## 20. (¬p ∧ s) ⇔ (¬q ∨ t) ∧ u

| p | q | s | t | u | ¬p | ¬p ∧ s | ¬q | ¬q ∨ t | (¬q ∨ t) ∧ u | (¬p ∧ s) ⇔ [(¬q ∨ t) ∧ u] |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| V | V | V | V | V | F | F | F | V | V | F |
| V | V | V | V | F | F | F | F | V | F | V |
| V | V | V | F | V | F | F | F | F | F | V |
| V | V | V | F | F | F | F | F | F | F | V |
| V | V | F | V | V | F | F | F | V | V | F |
| V | V | F | V | F | F | F | F | V | F | V |
| V | V | F | F | V | F | F | F | F | F | V |
| V | V | F | F | F | F | F | F | F | F | V |
| V | F | V | V | V | F | F | V | V | V | F |
| V | F | V | V | F | F | F | V | V | F | V |
| V | F | V | F | V | F | F | V | V | V | F |
| V | F | V | F | F | F | F | V | V | F | V |
| V | F | F | V | V | F | F | V | V | V | F |
| V | F | F | V | F | F | F | V | V | F | V |
| V | F | F | F | V | F | F | V | V | V | F |
| V | F | F | F | F | F | F | V | V | F | V |
| F | V | V | V | V | V | V | F | V | V | V |
| F | V | V | V | F | V | V | F | V | F | F |
| F | V | V | F | V | V | V | F | F | F | F |
| F | V | V | F | F | V | V | F | F | F | F |
| F | V | F | V | V | V | F | F | V | V | F |
| F | V | F | V | F | V | F | F | V | F | V |
| F | V | F | F | V | V | F | F | F | F | V |
| F | V | F | F | F | V | F | F | F | F | V |
| F | F | V | V | V | V | V | V | V | V | V |
| F | F | V | V | F | V | V | V | V | F | F |
| F | F | V | F | V | V | V | V | V | V | V |
| F | F | V | F | F | V | V | V | V | F | F |
| F | F | F | V | V | V | F | V | V | V | F |
| F | F | F | V | F | V | F | V | V | F | V |
| F | F | F | F | V | V | F | V | V | V | F |
| F | F | F | F | F | V | F | V | V | F | V |
