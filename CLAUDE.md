# SportsDB — contexto del proyecto

Aplicativo personal de Sergio (habla español; responde siempre en español, sin jerga técnica).
Base de datos deportiva + web de análisis orientada a apuestas, publicada con GitHub Pages.

## Cómo funciona

- **Rama `main`**: código. Cada push vuelve a publicar la web.
- **Rama `data`**: un único commit con `deportes_db.zip` (la base SQLite `deportes.db` comprimida).
  El workflow la reescribe cada día con `--force`; no tiene historial a propósito.
  En `main` NO hay copia de la base (había una vieja del 3-10-2026 y el informe de las 08:00 la leía por error hasta el
  15-10: tras `git fetch origin data` hacía `git fetch origin main`, que cambia FETCH_HEAD). Leer siempre `origin/data`.
- **Web con contraseña (13-11-2026, Sergio: privacidad frente a los jugadores de Rey de Pista)**: todas las páginas salen
  cifradas con la MISMA contraseña y clave que su panel de control (`candado.py` + `panel/candado.html`, copia de
  `portal/cifrado.py`/`candado.html` de portal-deportivo; sal en `clave.json`). Clave: secreto `PORTAL_KEY` de este repositorio
  (en el PC, `~/.portal_deportivo/clave.key`). `data.json` se publica cifrado como `data.enc` (el panel y la portada lo
  descifran). Mismo origen que el panel (sergio20.github.io): el navegador que ya entró allí entra aquí sin pedirla.
  Sin clave se publica solo un aviso de «falta la clave», nunca en abierto. OJO: el repositorio y sus ramas `avisos`,
  `vivo` y `data` siguen siendo públicos (la web en vivo lee `vivo.json` sin clave por la API de GitHub).
- **`.github/workflows/actualizar.yml`**: cada día a las 04:10 UTC (06:10 en Madrid en verano) descarga la base de la rama
  `data`, ejecuta `update_db.py`, comprueba (`scripts/check_db.py`), construye la web
  (`build_site.py` → `_site/`), la publica en Pages y guarda la base en `data`.
  Un push a `main` solo reconstruye y publica (no descarga datos ni toca `data`).
  Dos colas (`concurrency`): la de datos (diaria o a mano) y la de publicaciones por push (la nueva sustituye a la
  anterior). Si falla o falla alguna fuente, aviso por Telegram. **Guardia** (`guardia.yml`, cada hora, min. 41 →
  `scripts/guardia_datos.sh`): cancela ejecuciones atascadas en cola >30 min sin ninguna en marcha y, si pasadas las
  04:25 UTC (desde el 14-10; antes 05:15) la rama `data` no se ha guardado hoy después de las 03:00 UTC, relanza la actualización (máx. 3 al día, solo cuentan los suyos, no los del botón «Actualizar datos») y avisa por Telegram.
  El vigilante también la ejecuta cada 10 min (`vigilante.datos_guardia`): el 13/14-10-2026 el programador de GitHub dejó
  la guardia de cada hora 6 h sin lanzar y, además, contaba las pulsaciones del botón como relanzamientos y no relanzó. Motivo:
  el 5-10-2026 una publicación se quedó «en cola» toda la noche, bloqueó la cola única y el día 6 no hubo actualización.
  GitHub retrasa a veces horas la de las 04:10 (el 7-10-2026 arrancó a las 10:59): la guardia la cubre.
- Botón «Actualizar datos» (abajo a la derecha de todas las páginas, `ACTUALIZAR` en `build_site.py`): lanza `actualizar.yml` a mano
  con la API de GitHub. La clave (token de grano fino, solo este repo, «Actions: Read and write») la pega Sergio la primera vez y
  queda solo en su navegador (`localStorage`); nunca en el código. No lanza si ya hay una actualización en marcha.
  Tras lanzar, el botón sigue la ejecución (`seguir`: «Actualizando… (en cola/en curso)») y avisa al terminar; con éxito recarga la
  página sola, con fallo enseña el enlace al detalle.
- En el PC de Sergio: `bash sincronizar.sh` (Git Bash) trae el código y la base del día a `data/deportes.db`.

## Piezas

- `sportsdb/`: cargadores. `laliga.py` (football-data.co.uk, con cuotas), `euroleague.py` y
  `eurocup.py` (API oficial), `acb.py` (acb.com), `flashscore.py` (ligas nacionales y copas de los
  clubes de Euroliga; solo páginas públicas — NO usar el feed interno de Flashscore).
- `update_db.py`: actualización incremental de la temporada en curso (`--full` reconstruye todo).
- `build_halves.py`: tiro por mitades (tabla `basket_half_stats`), lo llama `update_db.py`. Las tres
  ligas: Euroliga/EuroCup de la API de tiros y Liga Endesa de la ficha por cuartos de live.acb.com.
  `build_timeline.py` saca la evolución del marcador de la Liga Endesa de la página «resumen».
- `export_panel.py` → `data.json` del panel. `export_live.py` → página en vivo con los valores
  habituales de cada equipo incrustados. `export_excel.py` → Excel (no se usa en la web).
- `panel/index.html`: el panel (pestañas Resultados, Rachas, Equipos, Tiro, Cara a cara, Cuotas,
  Simulador). Es un fragmento sin `<html>`: `build_site.py` le pone la cabecera.
- `panel/en_vivo_plantilla.html`: panel en directo de Euroliga/EuroCup. Lee en el navegador
  `live.euroleague.net/api/*` cada 5 s. Incluye el modelo de margen restante (constantes `K`,
  ajustadas con 2.660 partidos) y un registro de apuestas guardado en `localStorage`.
  Arriba, «Desfases ahora» revisa cada 20 s todos los partidos en directo de las dos competiciones
  y avisa cuando un favorito claro va peor de lo previsto por un acierto anormal (umbrales `FAV`,
  `GAP`, `Z`). Para probarlo sin partidos en directo: `en-vivo.html?demo=25` repite la última
  jornada jugada parada en el minuto 25. «Contexto del partido» muestra el nivel de cada equipo,
  si es recién llegado a la Euroliga y sus jugadores clave (marca los que no han aparecido en
  ninguna jugada pasados 10 minutos). Los datos los incrusta `export_live.py`.
  Segundo aviso, «Ritmo insostenible»: gana de 10+ anotando 20+ puntos por encima de su media ante
  un rival de su nivel (umbrales `LEAD`, `PACE_EXTRA`, `LEVEL_GAP`). Cada aviso trae «En el
  histórico» con los casos parecidos (`HISTORY`, de `scripts/remontadas.py`). En el registro de
  apuestas, la columna «Ahora» da para cada apuesta abierta la probabilidad actual y el «cierre
  justo» (importe × cuota × probabilidad) para decidir si aceptar el cash out de la casa.
  La fuente corta (error 429) si se le pide mucho: el escaneo lee como mucho 3 partidos por vuelta
  y cada uno cada 45 s (`SCAN_MAX`, `SCAN_EVERY`); tras un fallo la página espera 30 s.
  Tercer aviso, «Total desfasado» (`TOTAL_GAP`): el ritmo actual lleva a un total 18+ puntos
  distinto del esperable. Modelo del total: constantes `KT` (del exceso de ritmo solo se mantiene
  un 8 %). La calculadora y el registro admiten hándicap y total (más/menos); cada apuesta guarda
  el aviso que había (`kind`) y el registro resume el resultado por tipo de aviso. Faltas de los
  jugadores clave contadas en las jugadas (`foulTrouble`). Botón «Activar avisos con sonido»:
  pitido + notificación del navegador con cada aviso nuevo, también con la pestaña en segundo plano.
- `analisis.py`: motor de los informes. Recorre el histórico sin mirar el futuro, ajusta la
  previsión pre-partido por liga y comprueba el modelo en vivo (`K`, `KT`) al final de cada cuarto.
  `export_informes.py` lo vuelca en `jornada.html` (previsión de los próximos 6 días con descanso,
  carga de partidos y comparador de líneas; plantilla `panel/jornada_plantilla.html`) y en
  `funciona.html` (¿se cumplen las probabilidades?, avisos reproducidos con el histórico, entrada y
  salida; plantilla `panel/funciona_plantilla.html`). Si se cambian `K`/`KT` o los umbrales de los
  avisos en la plantilla en vivo, cambiarlos también en `analisis.py`.
- Banco de pruebas (`pruebas.html`, plantilla `panel/pruebas_plantilla.html`; `analisis.save_bank` → tabla
  `banco_pruebas` de la base): cada aviso enviado por Telegram cuenta como apuesta simulada de 500 € (`STAKE`) en cada
  una de sus tres líneas, a las cuotas aproximadas de la casa que dio Sergio (`ODDS`: 95 % 1,12 · 90 % 1,17 · rebajada 1,29 · 80 % 1,32 desde el 10-11-2026, más realistas según Sergio; antes 1,175 / 1,275 / 1,33 / 1,40. Rebajada y 80 en la misma proporción: cuota justa × 1,058. Desde el 10-11-2026 la tercera cartera del banco es la línea del 85 % (verde, `analisis._add85`, punto del 85 % de la campana calculado también sobre los avisos anteriores, cuota 1,24) en vez de la del 80; la del 80 sigue en `res` para «¿Funciona?»);
  una cartera por línea; importe y cuotas editables en la página. Cada apuesta se escribe corta («Breogán hándicap +29,5»,
  «Manresa menos de 28,5 puntos», con el periodo encima). Es un
  simulacro: Sergio no apuesta con esto y nunca se publican sus apuestas reales. El vigilante anota `res`/`final` en
  cada aviso al acabar el partido, así el banco no espera a la actualización diaria.
- `build_timeline.py`: marcador jugada a jugada (tabla `basket_timeline`), 60 partidos por
  actualización diaria porque la fuente limita; de ahí sale el apartado «Entrar y salir».
- Hándicaps de seguridad (`SAFE` en la plantilla en vivo y en `avisos.py`, `Z80/Z90/Z95` en
  `analisis.py`): línea neutra + 0,84 / 1,28 / 1,64 veces el margen de error; en el histórico
  aciertan 76-83 %, 87-93 % y 93-96 %. El «hándicap justo» (acierta 1 de cada 2) ya NO se muestra
  en ningún sitio por decisión de Sergio: solo líneas del 80 % en adelante. Recordarle siempre la
  cuota mínima (1,25 / 1,11 / 1,05).
- `avisos.py`: las reglas de los cuatro avisos en Python (desfase, ritmo, triples, total), espejo de
  la plantilla en vivo. `vigilante.py` las aplica en directo y manda cada aviso por Telegram
  (secretos `TELEGRAM_TOKEN` y `TELEGRAM_CHAT_ID` del repositorio); lo lanza
  `.github/workflows/vigilante.yml` en una cadena continua de tandas de 4,4 h, cada una lanza la siguiente
  haya partidos o no (el programador de GitHub se retrasa horas o se salta tandas; queda de respaldo cada hora, min. 23). También vigila
  la Liga Endesa leyendo la ficha pública de live.acb.com (`state_acb`: estado, cuarto, tiempo y
  tiros de equipo). El navegador no puede leer acb.com, así que el vigilante publica el estado de
  esos partidos cada minuto en `vivo.json` (rama `vivo`, un solo commit) y la web en vivo lo lee
  por la API de GitHub cada 90 s (límite: 60 lecturas/hora por conexión). En la página la Liga
  Endesa es la tercera competición (`data-comp="A"`): `acbGames()` convierte cada partido a la
  misma forma que los de Euroleague, así que sirven la tira, la vista de detalle, la calculadora
  y el registro; sus equipos van en `BASE` con el código numérico de acb.com. PRIORIDAD: Telegram.
  Revisión de cada partido cada 10 s con pocos partidos a la vez (`MIN_EVERY`) y hasta ~20 s con 8
  (`PER_EURO`, `PER_ACB`), una sola lectura por partido; si la fuente corta (429) suma segundos y
  luego los quita. La publicación para la web va en segundo plano para no retrasar los avisos.
  Antes de los partidos manda un mensaje previo con la agenda (`agenda`). Sin fuente en directo: LaLiga y las ligas nacionales de Flashscore (solo resultados).
  Cada aviso enviado queda en `avisos.json`
  (rama `avisos`, un solo commit) y `analisis.sent_log` lo resuelve para «¿Funciona?».
  Ensayo sin partidos: `python vigilante.py --repetir E2026 26 16`.
- Lecturas dudosas (`suspicious` en `vigilante.py`): acb.com a veces da unos segundos las estadísticas de equipo a
  cero al cambiar de cuarto o una copia vieja (marcador/reloj/tiros hacia atrás). Esas lecturas se descartan y no
  generan avisos (el 3-10-2026 salieron dos «Total desfasado» con 0-0 por esto). Una bajada repetida 4 veces se acepta
  (corrección del acta). `analisis.sent_log` ignora avisos con `anulado` o con 0-0 pasado el minuto 1.
- Reloj de las jugadas (`build_timeline.clock_left`, `clockLeft` en la plantilla en vivo): desde el 4-11-2026 la fuente de
  Euroliga/EuroCup da el último minuto de cada cuarto como «23.4» y, si no sabe la cifra, «23.?» o «??.?» (antes siempre «MM:SS»).
  Leerlo como número entero tumbaba la lectura del partido entero: «NO PUEDO LEER» en todos los partidos y ningún aviso.
  Ahora se entienden los dos formatos y lo ilegible cuenta como la mitad del minuto que marca MINUTE.
- Vigilancia de la vigilancia (todo por Telegram, para enterarse al momento): «HE ESTADO SIN VIGILAR» si una tanda
  arranca más de 10 min después de acabar la anterior con partidos en juego (`gap_step`, marca `tanda_fin` en
  `avisos.json`); «NO PUEDO LEER» si un partido falla 12 lecturas seguidas (y «Vuelvo a leer bien»); aviso si una tanda
  falla o no se puede lanzar la siguiente (pasos finales de `vigilante.yml`, con 5 reintentos). Cada partido se revisa
  en su propio `try`: un error con uno no para los demás. `send` reintenta 4 veces.
- Tabla de líneas (`avisos.line_table`): la casa casi nunca ofrece justo nuestras líneas, así que cada aviso trae
  «SI LA CASA TE OFRECE OTRA LÍNEA»: probabilidad y cuota mínima de cada línea entre el 80 y el 97 %, sacadas de la
  misma campana que las tres líneas del aviso (con dos de ellas se recupera centro y anchura).
- Desde el 10-11-2026 (Sergio) los avisos de Telegram traen CUATRO líneas con los colores del banco: 🔵 95 · 🟠 90 · 🟢 85 (`avisos.line_at`, va en `lines[85]`, un punto más segura si coincide con la rebajada; si coincide con la del 90 no sale) · 🟣 rebajada (`SHOW`, `ICON`).
- Mensaje de Telegram corto (`avisos.compact`, ~10 líneas, para decidir en segundos): por qué, mercado y periodo, las tres
  líneas con su cuota mínima y los botones (desde el 9-11-2026 sin «Otras» en el texto: las demás líneas, solo en los botones). La explicación larga (`describe`) solo va a la web.
  Desde el 8-11-2026 (Sergio: «desde la calle no sé en qué te basas») lleva «🎯 ¿Por qué?» (`avisos.shooting_why`): para cada
  equipo, puntos de más o de menos por acierto en lo que va de partido frente a su % habitual (`_xp`, base de `export_live.baseline`)
  y los tiros que más se apartan; anormal si ≥4 puntos y ≥1 desviación. Si ninguno tira raro, lo dice: el aviso se apoya solo en el histórico.
  Con 0 intentos de un tipo de tiro (p. ej. ningún tiro libre) dividía entre cero: el 11-11-2026 dejó en «NO PUEDO LEER» el
  Le Mans – Burgos (EuroCup) en cuanto saltó un aviso. Ahora `_pct` lo tolera y, si este bloque falla, el aviso sale sin él.
- Botones del aviso (`lines_kb`, `odds_kb`, `button_press` en `vigilante.py`): una tecla por línea (`avisos.offer_lines`);
  al tocarla, teclas de cuota alrededor de la mínima ya marcadas ✅/❌; al tocar una cuota sale al instante en pantalla si
  tiene valor y se anota en `casa`. «No aparece» abre las líneas más ajustadas que suele dar la casa (`casa_kb`,
  `avisos.market_lines`: del 30 al 80 % según nuestra campana) con su % al lado; Sergio toca la que ve y su cuota y queda
  anotada como las demás (con p < 80 avisa de que es arriesgada). Si la cuota de la casa no está entre las teclas, «✍️ Escribir la cuota de mi casa» pide el número (respuesta forzada; `ASK` y `ask`/`ask_of` en el aviso para que valga en la tanda siguiente) y contesta con nuestro % y cuota mínima frente a lo que cree la casa (100/cuota) (`verdict`, `answer_odds`). «Ninguna parecida» anota `none` una sola vez por aviso (`note_none`).
  Teclas de cuota en proporción a la mínima (sirven de 1,05 a 3). `analisis._casa` añade a cada anotación lo que cree la
  casa (`implied` = 100/cuota), el valor esperado (`ev`) y si esa línea se ganó (`hit`, con `avisos.line_hits`); el banco
  enseña en «Tu casa de apuestas» si ofrecía nuestras líneas, dónde pone las suyas, la ventaja por tipo de aviso y el
  balance apostando solo la oferta con más valor de cada aviso.
  Vale la última respuesta (8-11-2026), en los dos sentidos: una línea tras «No aparece» anula el «no aparece» (`note_line`)
  y un «No aparece» tras líneas anula esas líneas (`note_none`); `analisis._casa` aplica lo mismo a los registros antiguos sin
  marca `anulado`. Motivo: en el Burgos – Valencia del 8-11 tocó +8,5 a 1,26 mirando el hándicap del partido entero en un
  aviso del 3.er cuarto y luego «No aparece», que era lo bueno. Desde entonces los avisos de cuarto/2.ª parte llevan arriba
  «⚠️ APUESTA SOLO PARA EL 3.er CUARTO, NO PARA EL PARTIDO ENTERO» (`avisos.period_of`/`the_period`), y el periodo sale
  también en las teclas. Objetivo: ver dónde se le puede ganar a la casa. La cuenta del valor
  es la misma para botones y respuestas escritas (`value_of`). Un hilo (`listen`) escucha Telegram sin parar (espera
  larga de 25 s) para contestar al momento; `LOCK` protege el registro compartido. En el ensayo los botones responden
  (rehace la campana con `avisos_from_keyboard`) pero no anotan.
- Respuestas en Telegram (`replies_step` / `answer_reply` en `vigilante.py`): Sergio contesta a un aviso con la línea y
  la cuota de su casa («+7,5 1,12») y el vigilante responde al momento con el % de acierto (`avisos.prob_of_line`, misma
  campana que `line_table`), la cuota mínima y si tiene valor. Cada aviso guarda el número de su mensaje (`msg`) y las
  respuestas en `casa`; el banco de pruebas las enseña. Se leen con getUpdates (posición en la marca `tg_offset` de
  `avisos.json`) desde el hilo `listen`. Solo se atiende al chat de `TELEGRAM_CHAT_ID`. Respuesta «no aparece»
  (`NO_LINE`): igual que el botón. El banco de pruebas resume en «Tu casa de apuestas» cuántas veces no ofrecía nuestras
  líneas y cuántas ofertas tenían valor.
- Banco a 7-10-2026 (31 avisos, 3 días; 500 € a 1,175/1,275/1,40): línea 95 % 29/31 (+1.538 €), 90 % 24/31 (−200 €),
  80 % 20/31 (−1.500 €). Equilibrio: 1,07 / 1,29 / 1,55. Los de cuarto, por debajo de lo prometido (90 % 13/18, 80 % 12/18);
  fallos juntos en un mismo partido desigual (Baskonia 118-78 Girona). Muestra corta y muy agrupada por partidos.
  Las dos veces que Sergio miró la casa (6-10) no ofrecía nuestras líneas.
  CALIDAD ANTES QUE CANTIDAD (8-10-2026, decisión de Sergio). Por Telegram solo llega:
  · UN aviso por partido, el primero que salta (Bayern-Virtus 8-10 dio 4 en 4 minutos: casi la misma apuesta).
  · Solo reglas que en el histórico cumplen (línea 90 ≥ 90 % y 95 ≥ 94 %; las de cuarto con temporadas fuera del ajuste):
    `avisos.sendable` / `SEND_Q` = racha, tot_frio, mitad_fria, eq_frio; desfase; ritmo solo desde el minuto 28
    (`SEND_RITMO_MIN`). Fuera: paliza, eq_caliente, tot_caliente, mitad_caliente, ritmo antes del 28, y por rozar el
    límite total (90/95) y triples (90/94). `avisos.strongest` prefiere las que se mandan.
  · Solo las líneas del 95 y 90 (`avisos.SHOW`; la del 80 acertaba 70 % en directo); «Otras» y botones desde el 85 %
    (`LINES_FROM`). La del 80 se sigue calculando y el banco la conserva.
  Lo no enviado queda en `avisos.json` con `callado` = "partido" o "regla" (`vigilante.quiet_step`, `g["quiet"]`), se
  resuelve igual sin mandar nada (también los de cuarto) y el banco lo enseña APARTE en «Avisos callados»
  (`sent_log(...)["quiet"]`, `quietSummary` en la plantilla): no entra en las carteras ni en el freno. Con estas reglas,
  el 8-10 habrían llegado 2 avisos de 10. Pendiente, por decisión de Sergio: NO implementar aún una regla fija para
  sacar/recuperar reglas (se propuso: a los 30 partidos, 95 ≥ 93 % y 90 ≥ 87 %).
  Revisión cuantitativa (7-10): 31 avisos = 9 partidos; los del mismo partido fallan juntos. Desde entonces: solo un
  aviso de cuarto por partido y cuarto (`avisos.strongest`: la regla con más acierto fuera del ajuste, línea del 90; los
  descartados en `also`; el vigilante no manda otro si ya salió uno de ese cuarto) y cartera «Con tope de 500 € por
  partido» en el banco (solo el primer aviso de cada partido: 9/9, 8/9, 7/9 a 7-10). Estudio «Paliza»/«Equipo caliente»
  con el partido muy roto (2024+): con 15+ de diferencia la línea del 90 acierta 85-87 % frente a 88-91 % con menos;
  diferencia pequeña y dentro del ruido (n≈180), no se cambia nada. Ojo: en el histórico las líneas «del 90» de cuarto
  aciertan 87-93 % según la regla, no exactamente 90.
- Banco al día (10-11-2026, Sergio): al acabar cada partido con aviso, `vigilante.banco_step` (hilo aparte, marca `BANCO`) guarda
  `avisos.json` en la rama `avisos` y pide la web con `repository_dispatch` «publicar» (`actualizar.yml` lo trata como un push:
  solo rehace la web, cola `sportsdb-web`; la guardia y el botón no lo cuentan como actualización). Antes el banco solo se
  rehacía con la actualización diaria o un push. En Telegram, desde ese día, la línea rebajada va en negrita y con 🟣 a los
  dos lados (`purple_bold`; Telegram no tiene texto de color) y los resultados llevan el círculo de cada línea.
- Banco, 13-11-2026 (Sergio): en el registro ya no hay columna «Balance» con la suma de las líneas; cada línea lleva delante
  lo que deja ella sola (y «Tu casa», con su cuota real: `casaGain`). «Balance acumulado» son dos gráficas, v1 y v2 por
  separado (`runOf`, `SER5`), con una quinta serie negra discontinua «Tu casa»: en cada aviso, la línea anotada de la casa
  con más valor (`casaPick`), a su cuota real; sin anotación no apuesta. A 12-11: v1 9 apuestas 5 ganadas −1.292 €; v2 8, 5, −795 €.
- Resultado con la línea de su casa (13-11-2026, Sergio: «nunca me dices si con mi línea y mi cuota habría acertado»): el
  mensaje de resultado acaba con «👤 TU CASA DE APUESTAS» (`vigilante.casa_result`, en negrita): cada línea que anotó, GANADA o
  PERDIDA, y lo que deja por cada 100 € a su cuota; si no contestó, «⚪ SIN REGISTRAR»; si dijo que no había nada, «🚫 TU CASA NO
  OFRECÍA NADA PARECIDO». Reenviar un resultado como prueba: `vigilante.yml` con modo `resultado` y `apuesta` = número o
  «ultima» (`python vigilante.py --resultado N`, `resend_result`; lee la rama `avisos`, no cambia nada).
- Partidos aplazados (`unstarted_step` en `vigilante.py`): si la ficha de acb.com dice aplazado (estado o fecha
  cambiada) manda «PARTIDO APLAZADO» por Telegram y deja de vigilarlo; si cualquier partido sigue sin empezar 40 min
  después de su hora (`LATE`) manda «¿PARTIDO APLAZADO?», lo revisa cada 3 min y avisa si arranca; a las 2 h 30
  (`GIVE_UP`) lo deja. La web pone «Aplazado» / «¿Aplazado?» (`postponed()` en la plantilla en vivo). Sin comprobar aún
  con un aplazamiento real cómo marca la ficha de acb.com el estado; la regla de los 40 minutos no depende de ello.
- Quinto aviso, «Cuarto anormal» (solo lo calcula el vigilante; la web lo enseña tal cual desde
  `vivo.json`): al acabar cada cuarto, si un equipo metió ≤10 o ≥30, el cuarto tuvo ≤30 o ≥54
  puntos, un equipo lo perdió por 10+, o la primera parte tuvo ≤66 o ≥100, propone una apuesta para
  el periodo siguiente (puntos del equipo, total del cuarto, hándicap del cuarto o total de la 2.ª
  parte). Reglas y líneas en `analisis.Q_RULES` / `quarter_rules` (cuantiles del histórico,
  comprobados con temporadas que no intervienen); `avisos.quarter_alerts` y `settle_quarter`;
  el vigilante manda el resultado en cuanto termina el periodo apostado (`quarter_step`).
- `scripts/repaso.py --desde AAAA-MM-DD`: repasa partidos ya jugados minuto a minuto con las
  mismas reglas de aviso del panel y dice qué hándicap se habría ganado con cada línea.
- `scripts/patron_cuartos.py`: idea de Sergio de que los cuartos «se compensan». Con 7.727 partidos: quien pierde dos
  cuartos seguidos gana el siguiente un 48 % frente al 44 % normal para su nivel (+4 puntos, igual en 2021-24 y 2024-27).
  Se concentra en el favorito (nivel +2 o más): gana el siguiente un 61 % frente al 56 %; su hándicap +3,5 en ese cuarto
  acierta 81 % (75 % sin la condición). Empate y luego gana A → A pierde el 3.º: +4 puntos (50 %). Prórroga tras perder
  3.º y 4.º: 50 %, sin efecto. Convertido en el sexto aviso, «Racha de cuartos» (regla `racha` en `Q_RULES`, mismo
  circuito que «Cuarto anormal»: tipo `cuarto`, `sub="racha"`; nombre con `avisos.name_of`): el favorito
  (`RACHA_FAV`, se espera que gane cada cuarto por 0,5+) pierde dos cuartos seguidos (sin «paliza» en el último) → su
  hándicap en el cuarto siguiente. Desde el 5-10-2026 también si el favorito no ha ganado ninguno de los tres primeros cuartos aunque empatara alguno (`racha()` en `analisis.py` y `avisos.py`, idea de Sergio): 49 casos más que aciertan como los demás. 788 casos; con 2024+ fuera del ajuste acierta 84/93/98 %. Estudio aparte: un equipo se queda sin ganar ningún cuarto en el 14,5 % de los partidos (1 de cada 7, casi lo mismo que al azar); tras tres sin ganar, gana el 4.º el 49 % (favorito 63 % frente al 56 % normal).
  Criterio de Sergio para nuevos avisos: solo si la línea acierta 85 % o más, comprobado con temporadas que no
  intervienen, y más que la misma apuesta sin la anomalía. Descartados con ese criterio: favorito +6 que pierde al
  descanso → hándicap 2.ª parte (84 % con la línea del 85 %); quien gana de 20+ tras el 3.º → hándicap del rival en el
  4.º (con todas las ligas 88 %, pero en Liga Endesa/Euroliga/EuroCup y 2024+ solo 84 % y 86 % con las líneas del 85/90).
- `scripts/cronologia.py E2026 22 26`: un partido minuto a minuto (marcador, ritmo, máxima ventaja).
- `scripts/remontadas.py`: estudio con el histórico de qué pasa cuando el favorito va perdiendo
  al final de cada cuarto (cuánto recupera, cuántas veces cubre +2,5…+8,5) y cuánto bajan los
  equipos que suben de EuroCup a Euroliga (de ahí `EUROCUP_GAP` en `export_live.py`).
- En local no hay `python` en el PATH: usar `%LOCALAPPDATA%\Programs\Python\Python312\python.exe`.
  La base se saca de la rama `data` a `data/deportes.db` (carpeta ignorada por git).

- Revisión del sistema (7-10-2026): ver «Tareas programadas» abajo para no duplicar trabajo entre GitHub y las rutinas.

- Rapidez (7-10-2026): cada aviso guarda `lat` = {read: s desde la lectura de la fuente hasta que Telegram lo aceptó,
  poll: cada cuántos s se leía el partido} (`vigilante.lat_of`); `analisis._timing` añade `react` (s hasta el primer toque
  de Sergio). El banco lo enseña en «Rapidez de los avisos». No mide el retraso de la fuente frente a la tele.
- Freno automático (`analisis.rule_check`, `vigilante.freno_step`): por regla (tipo, o regla de cuarto), un aviso por
  partido; con `FRENO_MIN` = 40 partidos o más, si el límite alto del intervalo del 90 % de la línea del 90 no llega al
  `FRENO_TOPE` = 85 %, la regla se silencia (no manda avisos) y se avisa por Telegram; vuelve sola si mejora. Marcas
  `{freno, off}` en `avisos.json`.
- Informe semanal por Telegram los lunes y MENSUAL el día 1 (`informe.yml` → `scripts/informe_semanal.py`, `--mes`; a mano,
  entrada `periodo` = semana/mes). Desde el 16-11-2026 (Sergio): solo las cuatro líneas en uso con su color (🔵 95 · 🟠 90 ·
  🟢 85 · 🟣 rebajada en negrita, `bold_marks`), del periodo y de toda la v2, y «👤 TU CASA» (`casa_block`): líneas anotadas,
  cuota media, acierto medio nuestro frente al de la casa (100/cuota), cuántas con valor y balance apostando su línea a su
  cuota real. Después: por tipo, rapidez y freno. El mensual lanzado los 3 primeros días del mes cubre el mes anterior.
- % de la rebajada (16-11-2026, Sergio): todo mensaje de Telegram que la nombre dice a qué % se apuesta (`avisos.rebaja_pct`:
  su % real en la campana, 82-89, casi siempre 83-84): aviso, resultado («🧪 rebajada, la del 84 %»), informes e hito (media).
- Otros modos de `vigilante.yml`: `texto` manda un mensaje escrito a mano. El banco también se rehace al resolverse una
  apuesta de cuarto (`BANCO.set()` en `quarter_step`), no solo al acabar el partido.
- Estudios descartados (7-10-2026): cansancio (equipo con partido hace ≤2 días frente a rival con 3+): Liga Endesa +0,7 a
  +1,1 puntos frente a lo esperado (sin efecto, n≈240-280), Euroliga/EuroCup +0,3. Ausencia de la estrella (máximo
  anotador con 22+ min en sus 10 partidos previos, `basket_player_stats`): −1,2 puntos frente a lo esperado (±0,8,
  n=575; −1,6 en 2024+), demasiado poco y la casa ya lo sabe antes del partido. Ninguno se convierte en aviso.

- Fútbol en directo (9-10-2026, idea de Sergio: el grande que va perdiendo). `sportsdb/futbol_hist.py` carga de
  football-data.co.uk (solo desde GitHub: aquí está bloqueado) LaLiga, Premier, Bundesliga, Serie A y Ligue 1 desde 1995-96
  en la tabla `futbol_hist` (final, descanso y probabilidad 1X2 antes del partido sin margen; solo baja temporadas que
  faltan + la actual y la anterior; liga `futbol` de update_db). `futbol.py` → `futbol.html` (chuleta, plantilla
  `panel/futbol_plantilla.html`): por nivel del equipo (prob. de ganar) o equipo (Barça, Madrid, Atleti, Betis) y
  marcador al descanso, % y cuota mínima de 1X, X2, gana, marca en la 2.ª parte, AH +1,5 y +2,5 (y «prudente» con el
  extremo malo de la franja del 90 %). Solo hay descanso, no minuto de los goles. Primer estudio con 2021-26 (LaLiga):
  los tres grandes perdiendo por 1 al descanso no pierden solo el 48 % (cuota justa 2,09): el 1X a 1,30-1,40 no tiene valor.
  Avisos de LaLiga en directo (`futbol_live.py`, hilo aparte que arranca `vigilante.watch`): partidos y favorito de
  `futbol_prox` (fixtures.csv de football-data, cuotas antes del partido, se carga con la liga `futbol`); marcador de
  API-Football (`v3.football.api-sports.io`, secreto `FUTBOL_API_KEY`; plan gratis: 100 consultas/día y SOLO el directo
  `fixtures?live=all`, sin calendario ni resultados de la temporada actual). Se consulta cada `POLL` = 5 min solo mientras
  hay en juego un partido de LaLiga con favorito (55 %+ o Barça/Madrid/Atleti/Betis), dejando `RESERVE` consultas.
  Avisa cada vez que el marcador cambia con el favorito por detrás, en cualquier momento del partido (decisión de
  Sergio, 10-10-2026), y otra vez si pierde al descanso, con la chuleta (equipo y nivel); en la 2.ª parte advierte de que
  el histórico (del descanso) se queda corto: queda menos tiempo para remontar. Mensaje previo «⚽ LaLiga: partidos que vigilo hoy» (`Watcher.agenda`), «👀 Ya sigo en directo…» al leer cada
  partido por primera vez y «NO ENCUENTRO EN DIRECTO» si a los 20 min la fuente no lo da (nombres distintos). Marcas `{futbol: "<id>|<marcador>|HT"}` (y `agenda|…`, `leo|…`, `noleo|…`) en `avisos.json` (no entran en el banco). Prueba de la clave:
  `prueba_futbol.yml` → `scripts/prueba_futbol_api.py`. Sin probar aún con un partido real de LaLiga.

- Limpieza y LÍNEA REBAJADA (9-11-2026, decisión de Sergio tras el estudio de 422 avisos del 3-10 al 8-11): fuera de Telegram
  todo tipo que acierte menos del 85 %: «Racha de cuartos» (línea del 90: 15/20) y «2.ª parte fría» (2/5) salen de `SEND_Q`
  (quedan callados en el registro). Quedan: desfase, ritmo desde el min. 28, total frío del cuarto y equipo frío.
  Experimento: cada aviso lleva además una 🔵 línea rebajada (`avisos.REBAJA` = 82, `rebaja`/`with_rebaja`): el punto del
  82 % de su campana, redondeada a ,5 hacia el lado seguro y al menos 1 punto más ajustada que la del 90; va en
  `lines["82"]` y se resuelve como las demás. Motivo: la línea del 95 casi nunca aparece en la casa. Con lo registrado y
  las reglas que quedan habría acertado 41/45 (91 %), ~5 puntos por debajo de la del 95. En Telegram sale con su % real de
  la campana. En el banco de pruebas va aparte (`analisis._rb` → `row["rb"]`, `rebajaSummary`, color morado `--c82`):
  «En directo» (avisos que la llevaron) frente a «Simulada» (la misma cuenta sobre avisos anteriores). Cuota supuesta 1,29 (antes 1,33).
  Lo que la casa ofreció en 8 avisos: entre 3 y 10 puntos más ajustado que nuestra del 90, y en 7 de 8 la cuota pedía más
  acierto del que dábamos (sin valor); acertaron 4 de 8. Por debajo del 75 % prometido la campana falla (57-64 % real).
  Revisar el experimento con 30-40 avisos en directo.
  Ese mismo día, también por decisión de Sergio (pasan su listón del 85 %), vuelven a mandarse «Total caliente del cuarto»
  (`tot_caliente` en `SEND_Q`: 32/34 en la del 90) y el ritmo insostenible desde el inicio (`SEND_RITMO_MIN` = 0: 35/38).
  Sergio lo llama la «v2»: en el banco, los avisos con rebajada en directo van con fondo morado y la marca «v2» en todas las
  tablas (`isV2`, `tr.v2`); en el apartado del experimento, tabla «Apuesta por apuesta» con filtros (`rbTable`, `rbF`).
  HITO (orden de Sergio, «grabado a fuego»): a los 100 avisos v2 enviados y resueltos, revisar y decidir si se pasa a la
  «v3». `vigilante.v2_step` (`V2_META` = 100) avisa una sola vez por Telegram (marca `{hito_v2: 100}` en `avisos.json`) y
  una rutina de Claude lo comprueba cada día y avisa en el hilo del proyecto «Analizar acierto de los avisos de apuestas».

## Tareas programadas (todas en GitHub salvo el informe)

- `vigilante.yml`: cadena continua de tandas + respaldo cada hora (min. 23). Únicos avisos en directo.
- `actualizar.yml`: base y web a las 04:10 UTC (GitHub la retrasa a veces horas) y en cada push (solo web).
- `guardia.yml`: cada hora (min. 41). Relanza la actualización si falta la base del día. Pero el programador de GitHub retrasa
  6-8 h tanto la de las 04:10 como esta guardia (13-10-2026), así que además el vigilante (que arranca puntual, porque cada
  tanda lanza la siguiente) ejecuta `scripts/guardia_datos.sh` cada 10 min (`datos_guardia` en `vigilante.py`).
- `informe.yml`: lunes 07:37 UTC, informe semanal por Telegram.
- Rutina de Claude «Informe diario SportsDB» (08:00 Madrid): solo informa por correo; no relanza nada.
- La rutina antigua «Actualización diaria SportsDB» (carpeta del PC) se borró el 7-10-2026: la sustituye `actualizar.yml`.

- Asistentes especializados en `.claude/agents/` (de VoltAgent/awesome-claude-code-subagents, licencia MIT, commit 721e973):
  `quant-analyst`, `data-scientist` y `risk-manager`. Solo se usan si Sergio lo pide.

## Reglas

- No hay cuotas de baloncesto (ninguna fuente gratuita). Solo LaLiga tiene cuotas.
- Ningún dato personal en el repositorio: es público.
- Antes de dar algo por hecho, probarlo: `python build_site.py` y abrir `_site/` en un navegador.
- Sergio valora la franqueza: decir lo que no se ha podido verificar y no prometer certezas en apuestas.

## Pendiente

- Calendario de LaLiga (la fuente solo trae partidos jugados).
- Histórico completo de ligas nacionales extranjeras (Flashscore solo da lo reciente).
- Validar el modelo en vivo contra cuotas reales con el registro de apuestas.
- `EUROCUP_GAP` (9) sale de solo 6 equipos: revisarlo cuando haya más ascensos.
- Las bajas solo se detectan una vez empezado el partido; no hay fuente gratuita de lesiones previas.
- No hay cuotas en directo de baloncesto guardadas: no se puede medir cuánto se equivoca la casa,
  solo cuánto remonta el favorito. El registro de apuestas del panel es la forma de ir midiéndolo.
