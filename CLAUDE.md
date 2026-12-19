# vasco

Repositorio de trabajo de Jorge Urzúa para sus dos cuentas de Instagram.
Aquí están instaladas las skills `/ig-*` (en `.claude/skills/`).

## Dos cuentas, dos voces

| Cuenta | Quién habla | Carpeta |
| --- | --- | --- |
| Jorge Urzúa, periodista (personal) | Jorge, en primera persona ("yo") | `.claude/instagram/jorge/` |
| Vascospro, agencia de comunicaciones | La agencia ("nosotros") | `.claude/instagram/vascospro/` |

## Reglas para todas las skills `/ig-*`

1. **Antes de escribir, pregunta para qué cuenta es** si el pedido no lo dice.
   Nunca mezcles las dos voces en una misma pieza.
2. Las skills mencionan archivos en `~/.claude/instagram/`. En este repo, usa
   en su lugar la carpeta de la cuenta:
   - `~/.claude/instagram/voice.md` → `.claude/instagram/<cuenta>/voice.md`
   - `~/.claude/instagram/swipe.md` → `.claude/instagram/<cuenta>/swipe.md`
   - `~/.claude/instagram/log.md`   → `.claude/instagram/<cuenta>/log.md`
   El contenedor de la nube se borra entre sesiones; solo lo que está en el
   repo (y se hace commit) sobrevive.
3. **Idioma:** todo el contenido se escribe en español de Chile, salvo que
   Jorge pida otro idioma. Las herramientas `hookscore.py` y `beats.py` están
   calibradas para inglés: en español, úsalas solo como referencia y dilo.
4. **Nunca inventes** cifras, clientes, resultados ni citas. Si falta un dato,
   deja `{{dato}}` y márcalo.
5. Si `voice.md` de la cuenta todavía tiene campos `{{...}}` sin completar,
   avisa qué falta antes de escribir algo largo.
6. Nada se publica. Las skills escriben; Jorge publica.
7. **Entregables en Google Drive.** Jorge no abre archivos del repositorio. Todo libreto o
   análisis terminado se entrega como Google Doc en su Drive (cliente Marcelo Pino: carpeta
   con id 1FOKC_UOS9VSbrfO_NgZO3oVPbZPoPRus) y se le pasa el link. El repo queda como respaldo.
8. **Future pacing variado.** No abrir siempre con "Imagina…". Rotar fórmulas: dos futuros
   ("tienes dos opciones…"), afirmación ("este sábado vas a…"), "la próxima vez que…",
   reloj ("en tres horas podrías estar…"), POV / "te cuento lo que pasa…", y la consecuencia
   ("…y te vas a preguntar por qué no viniste antes").
9. **La Parrilla de Pino no está frente al mar.** Está en el campo, retirada: el mar se ve a lo
   lejos. Decir "entre el campo y el mar" o "con el mar a lo lejos", nunca "frente al mar".
