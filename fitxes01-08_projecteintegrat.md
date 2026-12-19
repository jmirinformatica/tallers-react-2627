# Projecte de repàs — Gestor de tasques amb React i json-server

Reconstrueix pas a pas un projecte complet amb els continguts de les **fitxes 01–08** per preparar l'examen. No és una activitat nova ni afegeix teoria: segueix les instruccions i consulta els apartats enllaçats quan necessitis recordar com es fa alguna cosa.

## Abans de començar

- Crea **un únic projecte nou de repàs**, separat del `hola-mon` dels tallers. Aquesta guia és una reconstrucció des de zero, no una continuació ni una migració de les dades anteriors.
- Fes servir JavaScript, components JSX i Node **22.22.3 o una versió compatible superior**.
- Construeix directament la versió amb API: **no facis abans un CRUD amb tasques a `localStorage`**.
- Treballa en ordre. No passis al pas següent fins que n'hagis comprovat el resultat.
- No cal reproduir el disseny dels tallers. Aplica Tailwind per obtenir una interfície llegible; prioritza el funcionament.
- No incorporis Redux, hooks personalitzats, biblioteques de peticions, proves amb Vitest ni desplegament: queden fora d'aquest repàs.
- No cal repetir `/descobreix` ni les APIs públiques de la Fitxa 07. Practica `fetch`, asincronia, validació de respostes, càrrega, errors i cancel·lació amb l'API de tasques.

## Resultat que has d'obtenir

| Ruta | Resultat |
| --- | --- |
| `/` | CRUD principal: formulari de creació, comptadors de tasques, filtre i llista amb accions de completar i eliminar. |
| `/tasques/:id` | Detall, canvi d'estat, edició del text i eliminació de la tasca. |
| `/rellotge` | Data i hora locals actuals, actualitzades cada segon. |
| `/about` | Presentació breu del projecte i enllaç de retorn a les tasques. |
| Qualsevol altra | Pàgina 404 amb un enllaç de retorn. |

Les tasques han de persistir a `db.json`; el filtre, a `localStorage`. El rellotge tindrà estat local: no el desis al context, a l'API ni al navegador. No hi ha pàgina de comptador.

La ruta de la llista a React és `/`; **l'endpoint de l'API continua sent `http://localhost:3001/tasques`**. No canviïs les adreces de les peticions en adaptar la navegació.

## Itinerari

1. [Preparar React i Tailwind](#pas-1--preparar-react-i-tailwind)
2. [Crear els components comuns](#pas-2--crear-els-components-comuns)
3. [Muntar les rutes i el layout](#pas-3--muntar-les-rutes-i-el-layout)
4. [Construir el rellotge amb estat, efecte i props](#pas-4--construir-el-rellotge-amb-estat-efecte-i-props)
5. [Preparar json-server](#pas-5--preparar-json-server)
6. [Crear el mòdul de l'API](#pas-6--crear-el-mòdul-de-lapi)
7. [Carregar i compartir les tasques](#pas-7--carregar-i-compartir-les-tasques)
8. [Mostrar, filtrar i comptar](#pas-8--mostrar-filtrar-i-comptar)
9. [Conservar el filtre](#pas-9--conservar-el-filtre)
10. [Crear tasques](#pas-10--crear-tasques)
11. [Completar, editar i eliminar](#pas-11--completar-editar-i-eliminar)
12. [Verificar tot el projecte](#pas-12--verificar-tot-el-projecte)

---

## Pas 1 — Preparar React i Tailwind

**Fitxers:** `package.json`, `vite.config.js`, `src/main.jsx`, `src/App.jsx` i `src/index.css`.

1. Crea el projecte i instal·la les dependències:

   ```bash
   npm create vite@latest repas-tasques -- --template react
   cd repas-tasques
   npm install
   npm install react-router@8.5.0
   npm install -D tailwindcss@4.3.3 @tailwindcss/vite@4.3.3
   ```

2. Mantén el connector de React de `vite.config.js` i afegeix-hi el de `@tailwindcss/vite`.
3. Substitueix els estils inicials de `src/index.css` per l'import `@import "tailwindcss";` i els ajustos mínims que necessitis.
4. Retira d'`App.jsx` el contingut de demostració i els imports de logos o CSS que ja no utilitzis. Mantén l'import d'`index.css` a `main.jsx`.
5. Mantén `StrictMode` i mostra provisionalment un títol amb alguna classe de Tailwind.
6. Executa `npm run dev` i obre l'adreça que indiqui Vite.

**Comprova:** el títol es veu amb els estils aplicats i no hi ha errors d'imports a la consola.

**Si necessites repassar:** [Fitxa 01, §1.2–1.5: projecte, estructura, JSX i components](Fitxa01.md#12-vite-i-el-projecte-react) i [§1.7: Tailwind](Fitxa01.md#17-tailwind-css-v4).

## Pas 2 — Crear els components comuns

**Fitxers:** `src/components/Boto.jsx`, `Targeta.jsx` i `Missatge.jsx`.

1. Crea un component per fitxer i exporta'l.
2. Implementa aquests contractes:

   | Component | Props | Què ha de renderitzar |
   | --- | --- | --- |
   | `Boto` | `variant = 'primari'`, `className = ''`, `children`, `...props` | Un botó amb contingut i props HTML transferides. |
   | `Targeta` | `titol`, `children` | Un contenidor amb títol i contingut interior. |
   | `Missatge` | `text`, `tipus = 'info'` | Un text amb un estil diferent segons el tipus. |

3. Dona a `Boto` les variants `primari`, `secundari` i `perill`. Fes que el tipus per defecte sigui `button`, però que es pugui sobreescriure amb `type="submit"`.
4. Dona a `Missatge` els tipus `info`, `exit` i `error`.
5. Selecciona els estils amb un objecte de classes completes; no construeixis noms de classes com `bg-${color}-500`.
6. Prova'ls temporalment a `App`: posa un missatge i un botó dins d'una targeta. Comprova que el botó rep un `onClick` i que `disabled` arriba al botó HTML.

**Comprova:** es renderitzen els `children`, el clic funciona i les variants són visibles. No guardis estat dins d'aquests tres components.

**Si necessites repassar:** [Fitxa 02, §1.2–1.5: props, callbacks, children i variants](Fitxa02.md#12-props-dades-del-pare-al-fill).

## Pas 3 — Muntar les rutes i el layout

**Fitxers:** `src/main.jsx`, `src/App.jsx`, `src/components/Layout.jsx` i cinc fitxers a `src/pages/`.

1. Crea `PaginaTasques`, `PaginaTasca`, `PaginaRellotge`, `PaginaAbout` i `PaginaNoTrobada`. De moment, posa-hi un títol que permeti distingir-les.
2. A `main.jsx`, envolta `App` amb **un sol** `BrowserRouter`, dins de `StrictMode`. Importa les eines del router de `react-router`.
3. Crea `Layout` amb capçalera, navegació, contingut principal i peu. Posa `NavLink` cap a `/` («Tasques»), `/rellotge` i `/about` («Sobre el projecte»); al de `/`, utilitza `end`.
4. Marca visualment l'enllaç actiu mitjançant `isActive` i posa `Outlet` al lloc on s'ha de veure cada pàgina.
5. A `App`, declara `Routes` i una ruta pare amb `Layout`. A dins, declara la ruta índex amb `PaginaTasques`, `tasques/:id`, `rellotge`, `about` i `*`. No creïs una segona ruta de llista a `/tasques`.
6. Completa `PaginaAbout` amb una `Targeta`, una presentació breu del gestor i un `Link` cap a `/`. A la pàgina 404, posa també un missatge i un `Link` de retorn a `/`.
7. Retira el muntatge provisional del pas 2; reutilitzaràs els components a les pàgines.

**Comprova:** pots navegar sense recarregar el document, el menú marca la secció correcta i `/inventat` mostra el 404. La ruta `/tasques/1` encara només ha de mostrar el títol provisional.

**Si necessites repassar:** [Fitxa 06, §1.3–1.8: router, enllaços, layout, paràmetres i 404](Fitxa06.md#13-browserrouter-routes-i-route).

## Pas 4 — Construir el rellotge amb estat, efecte i props

**Fitxers:** `src/pages/PaginaRellotge.jsx` i `src/components/Rellotge.jsx`.

1. Declara a `PaginaRellotge` un estat `ara`, amb inicialització diferida: `useState(() => new Date())`.
2. Crea un `useEffect` amb dependències `[]`. A dins, crida `setInterval` amb una funció que executi `setAra(new Date())` cada **1000 ms**. Guarda l'identificador retornat en una constant local de l'efecte.
3. Retorna una funció de neteja que executi `clearInterval` amb aquell identificador. No creïs l'interval durant el render ni el desis al context. Mantén `StrictMode`.
4. Crea `Rellotge({ ara })` sense estat ni efectes propis. Calcula durant el render:
   - l'hora amb `ara.toLocaleTimeString('ca-ES', { hour: '2-digit', minute: '2-digit', second: '2-digit' })`;
   - la data amb `ara.toLocaleDateString('ca-ES', { weekday: 'long', day: 'numeric', month: 'long', year: 'numeric' })`.
5. Mostra l'hora i la data calculades. No guardis aquests textos en dos estats addicionals; deriva'ls de la mateixa instantània `ara`.
6. A `PaginaRellotge`, munta `Rellotge` dins d'una `Targeta` i passa-li `ara` per prop. Indica que es mostra la data i hora locals de l'equip, sense consultar cap API.

**Comprova:** en entrar a `/rellotge`, veus la data i hora actuals amb segons que avancen. Ves a `/about` i torna: el rellotge es munta amb l'hora actual, no amb una hora antiga. Per comprovar la neteja, pots afegir temporalment un `console.log` dins de l'interval: ha de deixar d'aparèixer quan surtis de la pàgina. Retira'l després de la prova.

**Si necessites repassar:** [Fitxa 01, §1.6: estat](Fitxa01.md#16-estat-i-esdeveniments), [Fitxa 02, §1.2: props](Fitxa02.md#12-props-dades-del-pare-al-fill), [Fitxa 05, §1.4: inicialització diferida](Fitxa05.md#14-lazy-initialization-inicialització-diferida-de-usestate) i [Fitxa 07, §1.8: neteja dels efectes](Fitxa07.md#18-condicions-de-cursa-i-abortcontroller). El rellotge és una variació del repàs: utilitza les funcions natives de JavaScript [`setInterval`](https://developer.mozilla.org/en-US/docs/Web/API/Window/setInterval), [`clearInterval`](https://developer.mozilla.org/en-US/docs/Web/API/Window/clearInterval) i [`Date`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date), sense dependències ni hooks nous.

## Pas 5 — Preparar json-server

**Fitxers:** `package.json` i `db.json`, a l'arrel del projecte.

1. Instal·la la versió del taller:

   ```bash
   npm install -D json-server@1.0.0-beta.15
   ```

2. Afegeix als scripts de `package.json`, sense eliminar els altres:

   ```json
   "api": "json-server db.json --port 3001"
   ```

3. Crea `db.json` amb aquestes dades inicials:

   ```json
   {
     "tasques": [
       { "id": "1", "text": "Repassar props i estat", "feta": true },
       { "id": "2", "text": "Practicar useContext", "feta": false },
       { "id": "3", "text": "Preparar el CRUD amb json-server", "feta": false }
     ]
   }
   ```

4. Conserva una còpia inicial del JSON per poder restaurar les dades.
5. Mantén dues terminals obertes dins del projecte: `npm run api` en una i `npm run dev` a l'altra.
6. Obre `http://localhost:3001/tasques` al navegador. Si has de canviar el port, canvia'l també a la URL del mòdul d'API del pas següent.

**Comprova:** veus un array de tres tasques; els identificadors són strings, `text` és un string i `feta` és un booleà. No hi posis dades personals: aquest servidor només és per practicar en local.

**Si necessites repassar:** [Fitxa 08, §1.3–1.5: json-server, preparació i model](Fitxa08.md#13-què-és-json-server).

## Pas 6 — Crear el mòdul de l'API

**Fitxer:** `src/api/tasques.js`.

1. Declara `URL_TASQUES` amb `http://localhost:3001/tasques`.
2. Crea `esTascaValida(tasca)`: comprova que no sigui `null`, que sigui un objecte i que tingui `id` string, `text` string i `feta` booleà.
3. Exporta aquestes funcions asíncrones:

   | Funció | Petició | Retorn quan funciona |
   | --- | --- | --- |
   | `obteTasques(signal)` | `GET /tasques`, amb el `signal` rebut | Array de tasques vàlides. |
   | `creaTasca(text)` | `POST /tasques`, amb `{ text, feta: false }` | Tasca creada pel servidor, amb el seu `id`. |
   | `actualitzaTasca(id, canvis)` | `PATCH /tasques/:id`, amb `canvis` | Tasca actualitzada retornada pel servidor. |
   | `eliminaTasca(id)` | `DELETE /tasques/:id` | No cal retornar dades. |

4. A totes les funcions, espera el `fetch`, comprova `resposta.ok` i llança un `Error` amb un missatge útil si falla.
5. A `POST` i `PATCH`, envia `Content-Type: application/json` i converteix el cos amb `JSON.stringify`. **No generis l'id al client.**
6. A `GET`, espera `resposta.json()` i valida l'array amb `Array.isArray` i `.every(esTascaValida)`. Valida també l'objecte retornat pel `POST` i el `PATCH`.
7. Al `DELETE`, no intentis llegir un JSON que no necessites.
8. No capturis aquí els errors per convertir-los en un array buit: deixa que arribin al provider.

**Comprova:** les quatre funcions estan exportades i el mòdul no conté JSX, estat de React ni accés a `localStorage`. Les provaràs des de la interfície als passos següents.

**Si necessites repassar:** [Fitxa 07, §1.3–1.4: async/await i fetch](Fitxa07.md#13-asincronia-promises-i-asyncawait), [§1.7: forma de les respostes](Fitxa07.md#17-json-amb-formes-diferents-i-adaptadors) i [Fitxa 08, §1.6–1.9: GET, POST, PATCH i DELETE](Fitxa08.md#16-llegir-amb-get).

## Pas 7 — Carregar i compartir les tasques

**Fitxers:** `src/context/TasquesContext.js`, `src/context/TasquesProvider.jsx`, `src/main.jsx` i `src/pages/PaginaTasques.jsx`.

1. Crea i exporta `TasquesContext` amb `createContext`.
2. Crea `TasquesProvider({ children })`. Declara aquests estats inicials:

   | Estat | Valor inicial |
   | --- | --- |
   | `tasques` | `[]` |
   | `carregant` | `true` |
   | `error` | `''` |
   | `errorAccio` | `''` |
   | `enviant` | `false` |
   | `recarregar` | `0` |

3. Crea un `useEffect` amb dependència `[recarregar]`. A dins:
   - crea un `AbortController` propi d'aquesta execució;
   - declara una funció interna `async` i executa-la;
   - activa la càrrega i neteja els errors abans de començar;
   - espera `obteTasques(controlador.signal)` i desa les dades;
   - captura els errors: ignora `AbortError` i mostra els altres a `error`;
   - al `finally`, desactiva la càrrega només si el senyal no està avortat;
   - retorna des de l'efecte la funció de neteja que executa `controlador.abort()`.
4. No escriguis `useEffect(async () => ...)` ni cridis `fetch` durant el render.
5. Crea `recarregaTasques()`, que incrementi `recarregar` amb una actualització funcional.
6. Exposa amb `value` les dades, els estats i el reintent. Més endavant hi afegiràs les accions del CRUD. Renderitza `{children}` dins del provider del context.
7. A `main.jsx`, col·loca **un únic** `TasquesProvider` dins de `BrowserRouter` i per sobre d'`App`. No el posis dins d'una pàgina ni d'una ruta.
8. A `PaginaTasques`, consumeix el context amb `useContext(TasquesContext)`. Mostra:
   - càrrega mentre `carregant` sigui cert;
   - error i botó «Torna a provar» si la lectura falla;
   - provisionalment, el nombre de tasques quan la lectura funcioni.
9. Mantén tots els hooks abans dels retorns condicionals.

**Comprova:** apareixen tres tasques carregades. Atura l'API i recarrega la pàgina: apareix un error, no un estat buit. Torna a engegar-la i prem el reintent: es recuperen les dades. Mantén `StrictMode` encara que vegis una petició inicial cancel·lada en desenvolupament.

**Si necessites repassar:** [Fitxa 04, §1.2–1.5: context, provider i límits](Fitxa04.md#12-les-tres-peces-del-context), [Fitxa 07, §1.5–1.6: efecte i estats](Fitxa07.md#15-useeffect-i-càrrega-de-dades) i [§1.8: cancel·lació i neteja](Fitxa07.md#18-condicions-de-cursa-i-abortcontroller).

## Pas 8 — Mostrar, filtrar i comptar

**Fitxers:** `src/pages/PaginaTasques.jsx`, `src/components/LlistaTasques.jsx`, `Tasca.jsx` i `FiltreTasques.jsx`.

1. A `PaginaTasques`, declara provisionalment `filtre` amb valor inicial `'totes'`.
2. Calcula els comptadors globals de pendents i fetes a partir de `tasques`, durant el render. No els guardis en estats ni els calculis sobre la llista filtrada.
3. Crea `FiltreTasques({ filtre, onCanviaFiltre })` amb tres botons: `totes`, `pendents` i `fetes`. Genera'ls des d'un array, amb `key` estable, i destaca el seleccionat.
4. Crea `LlistaTasques({ filtre })`. Llegeix `tasques` directament del context i calcula la llista filtrada amb `.filter()`, sense modificar l'array original.
5. Crea `Tasca({ tasca })`. Mostra el text, l'estat i un `Link` cap a `/tasques/${tasca.id}`. De moment no hi posis controls de modificació: els connectaràs al pas 11.
6. A `LlistaTasques`, genera els components `Tasca` amb `.map()` i `key={tasca.id}`. Distingeix entre «no hi ha tasques» i «no hi ha resultats per a aquest filtre».
7. Munta filtre, comptadors i llista a la branca de lectura correcta de `PaginaTasques`. Passa `filtre` a la llista i `filtre`/`setFiltre` al selector; no creïs un context de filtre.

**Comprova:** amb les dades inicials, veus dues pendents i una feta. Filtrar no canvia els comptadors globals ni `db.json`. El detall encara és provisional; el completaràs al pas 11.

**Si necessites repassar:** [Fitxa 03, §1.5–1.7: arrays, validació i estat derivat](Fitxa03.md#15-arrays-a-lestat), [Fitxa 04, §1.5: què no va al context](Fitxa04.md#15-què-no-posarem-al-context) i [Fitxa 02, §1.6: key](Fitxa02.md#16-llistes-i-key).

## Pas 9 — Conservar el filtre

**Fitxer:** `src/pages/PaginaTasques.jsx`.

1. Declara la clau `hola-mon.filtre` i els valors permesos: `totes`, `pendents` i `fetes`.
2. Crea fora del component `llegeixFiltre()` amb `try/catch`: llegeix la clau, interpreta el JSON i retorna el valor només si és permès. Si no hi ha dada, és incorrecta o es produeix un error, retorna `'totes'`.
3. Substitueix l'estat provisional per `useState(llegeixFiltre)`, passant la funció sense cridar-la.
4. Afegeix un efecte amb dependència `[filtre]` que desi `JSON.stringify(filtre)`. Protegeix també l'escriptura amb `try/catch`; si falla, el filtre ha de continuar funcionant durant la visita.
5. No moguis el filtre al context ni hi afegeixis un hook propi. No llegeixis ni desis les tasques a `localStorage`.

**Comprova:** selecciona «Pendents», ves al rellotge o a about i torna a les tasques (`/`). El filtre es recupera; també després de recarregar. A les eines del navegador, posa un JSON incorrecte o un valor no permès a la clau i recarrega: es recupera `'totes'` sense trencar l'aplicació.

**Si necessites repassar:** [Fitxa 05, §1.3–1.8: JSON, inicialització diferida, efecte i protecció](Fitxa05.md#13-convertir-dades-amb-json) i [Fitxa 08, §1.11: persistència del filtre](Fitxa08.md#111-per-què-el-filtre-continua-a-localstorage).

## Pas 10 — Crear tasques

**Fitxers:** `src/context/TasquesProvider.jsx`, `src/components/FormulariTasca.jsx` i `src/pages/PaginaTasques.jsx`.

1. Al provider, crea `afegeixTasca(text)` asíncrona amb aquest recorregut:
   - activa `enviant` i neteja `errorAccio`;
   - espera `creaTasca(text)`;
   - afegeix a l'estat **la tasca retornada pel servidor**, amb actualització funcional i spread;
   - retorna `true` si funciona;
   - si falla, desa un missatge a `errorAccio` i retorna `false`;
   - desactiva `enviant` al `finally`.
2. Afegeix l'acció al `value` del context. No exposis directament `setTasques` als components.
3. Crea `FormulariTasca` amb estats locals per al text i l'error de validació. Consumeix `afegeixTasca` i `enviant` del context.
4. Posa una etiqueta i un input controlat amb `value`, `onChange` i màxim 80 caràcters. Mostra el recompte de caràcters sense estat addicional.
5. Gestiona l'enviament amb `onSubmit` i `preventDefault()`. Aplica `trim()` al text i rebutja el buit o només espais amb un missatge, sense enviar la petició.
6. Espera el resultat d'`afegeixTasca`. Buida el text i la validació **només si retorna `true`**. Neteja la validació quan es torni a escriure.
7. Utilitza `Boto` amb `type="submit"`, desactiva'l amb `enviant` i mostra un text d'enviament mentre espera.
8. A la branca de dades carregades de `PaginaTasques`, munta el formulari i mostra `errorAccio` separat de l'error de lectura.

**Comprova:** crear una tasca actualitza la llista, els comptadors de tasques i `db.json`; després de recarregar encara existeix. Atura l'API amb la pàgina ja carregada i intenta crear-ne una: el text es conserva, apareix l'error d'acció i pots reintentar quan torni el servidor.

**Si necessites repassar:** [Fitxa 03, §1.2–1.3: formularis controlats i submit](Fitxa03.md#12-formularis-controlats), [§1.6: validació](Fitxa03.md#16-validació), [Fitxa 08, §1.7: POST](Fitxa08.md#17-crear-amb-post) i [§1.10: errors i enviament](Fitxa08.md#110-errors-càrrega-i-accions).

## Pas 11 — Completar, editar i eliminar

**Fitxers:** `src/context/TasquesProvider.jsx`, `src/components/Tasca.jsx`, `FormulariEdicioTasca.jsx` i `src/pages/PaginaTasca.jsx`.

### 11.1 Connectar les accions del provider

1. Crea `toggleTasca(id)`, `actualitzaText(id, text)` i `eliminaTasca(id)` asíncrones. Importa la funció API d'eliminació amb un àlies si coincideix amb el nom de l'acció.
2. Segueix el mateix contracte que a la creació: `enviant`, neteja d'`errorAccio`, `try/catch/finally` i retorn `true` o `false`.
3. Per completar, busca la tasca actual i envia només `{ feta: !tasca.feta }` amb `PATCH`. Si no existeix a l'estat, retorna `false`.
4. Per editar, envia només `{ text }` amb `PATCH`.
5. Després d'un `PATCH` correcte, substitueix la tasca amb `.map()` i la resposta del servidor. Pots compartir aquests passos en una funció interna del provider.
6. Per eliminar, espera el `DELETE` i després retira la tasca amb `.filter()`.
7. No canviïs l'estat de tasques abans de confirmar l'èxit de la petició. Afegeix les tres accions al context.

### 11.2 Connectar les accions de la llista

1. A `Tasca`, consumeix del context `toggleTasca`, `eliminaTasca` i `enviant`; continua rebent només `tasca` per prop.
2. Afegeix un checkbox controlat amb `checked={tasca.feta}` i un `onChange` que executi el toggle d'aquell identificador.
3. Afegeix un botó d'eliminar amb un callback que passi l'id correcte.
4. Desactiva checkbox i botó amb `enviant`. No passis aquestes accions a través de `LlistaTasques`.

### 11.3 Construir el detall

1. A `PaginaTasca`, llegeix `id` amb `useParams` i prepara `useNavigate`. Consumeix el context directament.
2. Resol els casos **en aquest ordre**: càrrega; error de lectura amb reintent; cerca de la tasca; tasca no trobada; detall correcte.
3. Busca amb `.find()` i compara els identificadors com a strings. No converteixis el paràmetre a número ni facis una segona còpia de la tasca en un estat local.
4. Mostra text, estat i identificador. Afegeix un `Link` per tornar a `/`, un botó de toggle i un d'eliminació.
5. En eliminar des del detall, espera el resultat i executa `navigate('/', { replace: true })` **només si retorna `true`**.
6. Mostra `errorAccio` al detall i desactiva les accions amb `enviant`. Si falla l'eliminació, queda't al detall i conserva les dades.

### 11.4 Afegir el formulari d'edició

1. Crea `FormulariEdicioTasca({ tasca })` amb text local inicialitzat a `tasca.text`, error local i consum directe d'`actualitzaText`/`enviant`.
2. Posa un input controlat de màxim 80 caràcters, etiqueta, recompte de caràcters i botó de submit.
3. Evita la recàrrega del formulari, aplica `trim()` i rebutja el text buit. Si el text és igual a l'actual, mostra «No has canviat el text» sense enviar `PATCH`.
4. Espera `actualitzaText(tasca.id, textNet)`. Si funciona, neteja la validació; si falla, conserva el que s'havia escrit.
5. Desactiva el botó mentre s'envia. Munta el formulari al detall amb `key={tasca.id}` perquè cada tasca tingui la seva instància.

**Comprova:** completar, editar i eliminar persisteixen després de recarregar. El text editat apareix també a la llista. Amb l'API aturada, no es modifica la còpia en memòria i no es navega després d'una eliminació fallida.

**Si necessites repassar:** [Fitxa 03, §1.5: arrays immutables](Fitxa03.md#15-arrays-a-lestat), [Fitxa 06, §1.6–1.7: paràmetres i navegació programàtica](Fitxa06.md#16-rutes-dinàmiques-i-useparams), [Fitxa 08, §1.8–1.10: PATCH, DELETE i errors](Fitxa08.md#18-actualitzar-amb-patch) i [apartat 4: edició i detall](Fitxa08.md#4-activitat-3--actualitzar-i-editar-tasques).

## Pas 12 — Verificar tot el projecte

### 12.1 Revisar els fitxers i el repartiment de responsabilitats

Compara el projecte amb aquesta estructura. No cal crear cap altra capa:

```text
repas-tasques/
├── db.json
├── index.html
├── package.json
├── package-lock.json
├── vite.config.js
└── src/
    ├── main.jsx
    ├── App.jsx
    ├── index.css
    ├── api/
    │   └── tasques.js
    ├── context/
    │   ├── TasquesContext.js
    │   └── TasquesProvider.jsx
    ├── components/
    │   ├── Boto.jsx
    │   ├── Targeta.jsx
    │   ├── Missatge.jsx
    │   ├── Layout.jsx
    │   ├── Rellotge.jsx
    │   ├── FiltreTasques.jsx
    │   ├── LlistaTasques.jsx
    │   ├── Tasca.jsx
    │   ├── FormulariTasca.jsx
    │   └── FormulariEdicioTasca.jsx
    └── pages/
        ├── PaginaTasques.jsx
        ├── PaginaTasca.jsx
        ├── PaginaRellotge.jsx
        ├── PaginaAbout.jsx
        └── PaginaNoTrobada.jsx
```

- **API:** peticions, serialització, comprovació HTTP i validació de respostes.
- **Provider únic:** còpia en memòria de les tasques, càrrega, reintent i accions remotes.
- **PaginaTasques:** filtre local persistent i comptadors derivats.
- **PaginaRellotge:** instant actual en estat local i interval amb neteja; `Rellotge` rep la dada per prop i en deriva els textos.
- **Formularis:** text i validació locals; accions asíncrones del context.
- **Components presentacionals:** props, callbacks i composició, sense persistència pròpia.

### 12.2 Executar les comprovacions manuals

Fes les proves d'error després de les de funcionament normal. Restaura les dades inicials amb l'API aturada si necessites repetir el recorregut.

| Prova | Resultat esperat |
| --- | --- |
| Arrencar API i Vite | La interfície carrega les tasques de `db.json`. |
| Navegar entre tasques, rellotge i about | S'activa l'enllaç correcte sense recarregar el document. |
| Obrir el rellotge | Mostra data i hora locals actuals amb segons que avancen. |
| Sortir del rellotge i tornar-hi diverses vegades | Es neteja l'interval en sortir; en tornar, es mostra l'hora actual amb un únic interval actiu. |
| Obrir rellotge i about amb l'API aturada | Les dues pàgines funcionen sense dependre de la càrrega de tasques. |
| Crear amb text buit o només espais | Es mostra validació i no s'envia `POST`. |
| Crear una tasca | Rep un id del servidor, apareix a la llista i es desa al JSON. |
| Filtrar per pendents i fetes | Canvia la llista, no els comptadors globals ni les dades del servidor. |
| Canviar d'estat des de llista i detall | S'envia `PATCH`, canvien els comptadors i el canvi persisteix. |
| Editar el text | Canvien detall i llista; recarregar conserva l'edició. |
| Desar el mateix text o un text buit | Apareix validació i no s'envia `PATCH`. |
| Eliminar des de la llista | Desapareix la tasca només després de l'èxit del `DELETE`. |
| Eliminar des del detall | S'elimina i es navega a `/` només quan funciona. |
| Enviar amb la xarxa alentida | Es desactiven els botons de desament/eliminació i els controls de toggle mentre s'envia. |
| Recarregar després de cada operació | Les dades continuen igual a l'API. |
| Canviar de pàgina i tornar | Les tasques continuen al provider i el filtre es recupera del navegador. |
| Posar JSON corrupte o un filtre no permès al navegador | Es recupera `totes` sense errors no capturats. |
| Obrir directament el detall d'un id existent | Es mostra càrrega abans del detall, no una falsa inexistència. |
| Obrir `/tasques/inventat` i `/inventat` | Es distingeixen «Tasca no trobada» i pàgina 404. |
| Aturar l'API abans de carregar llista o detall | Apareix error de lectura amb reintent, no «no hi ha tasques». |
| Aturar l'API després de carregar i provar cada acció | Es mostra error d'acció; dades i text es conserven; eliminar al detall no navega. |
| Tornar a engegar l'API i reintentar | Es recuperen lectura i accions; desapareix l'error corresponent. |

Obre **Network** per comprovar mètode, URL, cos i resposta de cada operació. Mira també la consola: no hi ha d'haver errors de React ni avisos de `key`.

Executa finalment:

```bash
npm run build
```

**Comprova:** la build acaba correctament. No lliuris `node_modules`, `dist` ni fitxers `.env`.

### 12.3 Ho sé fer de manera autònoma?

- [ ] Puc crear el projecte i configurar Tailwind i el router.
- [ ] Puc separar components i decidir què arriba per props i què es consumeix amb context.
- [ ] Puc passar un callback amb arguments sense executar-lo durant el render.
- [ ] Puc gestionar un formulari controlat i validar-lo abans d'enviar.
- [ ] Puc actualitzar arrays sense mutar-los i calcular dades derivades sense duplicar estat.
- [ ] Puc posar un provider per sobre de les rutes i consumir-lo amb `useContext`.
- [ ] Puc recuperar i desar el filtre amb inicialització diferida i `useEffect`.
- [ ] Puc carregar dades amb una funció asíncrona dins d'un efecte i retornar-ne la neteja.
- [ ] Puc actualitzar un rellotge amb estat local i netejar l'interval quan es desmunta la pàgina.
- [ ] Puc distingir càrrega, error de lectura, error d'acció i enviament.
- [ ] Puc implementar `GET`, `POST`, `PATCH` i `DELETE` comprovant `resposta.ok`.
- [ ] Puc esperar el resultat abans de buidar un formulari, canviar les dades o navegar.
- [ ] Puc obtenir un paràmetre de ruta, resoldre el detall i controlar la inexistència.

Si una casella queda pendent, torna al pas corresponent, consulta la fitxa enllaçada i repeteix-lo fins que el puguis completar de manera autònoma.

[Torna a l'índex de tallers](README.md) · [Consulta la Fitxa 08](Fitxa08.md)
