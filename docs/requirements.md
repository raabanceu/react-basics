# Cerințe pentru aplicația de învățare React

## 1. Rezumat

Aplicația va fi o aplicație interactivă de învățare React pentru QA Automation Engineer începători în dezvoltarea web. Utilizatorii au experiență cu Java sau alte limbaje de programare, dar nu au experiență necesară cu JavaScript, HTML, CSS ori React.

Scopul este ca utilizatorul să învețe treptat conceptele React necesare pentru a construi, organiza și testa aplicații React. Conceptele trebuie înțelese prin explicații, exerciții mici, implementare în aplicație și verificare.

Nu se va genera din start aplicația completă și nici soluțiile complete ale lecțiilor. Utilizatorul va participa activ la scrierea codului și la rezolvarea problemelor.

## 2. Audiență țintă

- Începători în dezvoltarea web.
- QA Automation Engineer care știu un limbaj precum Java.
- Utilizatori care pot avea cunoștințe despre HTML, CSS și browser, dar nu au experiență obligatorie cu acestea.
- Utilizatori care nu sunt presupuse că cunosc JavaScript, React, Node.js, npm, Vite ori instrumente de testare frontend.

Cunoștințele Java pot fi folosite pentru analogii didactice, dar nu trebuie tratate ca echivalent direct al comportamentului JavaScript sau React.

## 3. Rezultate așteptate

La finalul programei de învățare, utilizatorul trebuie să poată:

- explica conceptele fundamentale și intermediare React;
- scrie și organiza componente React;
- folosi JSX și JavaScript modern în contexte React;
- utiliza props, state, evenimente și formulare;
- aplica randare condiționată și randare în liste;
- înțelege efectele, dependențele și cleanup-ul;
- utiliza hook-uri integrate și hook-uri personalizate;
- împărtăși date cu Context API când este potrivit;
- naviga între pagini într-o aplicație React;
- solicita și gestiona date asincrone;
- construi formulare validate și interfețe accesibile;
- scrie și rula teste Vitest și React Testing Library;
- organiza o aplicație React mică sau medie;
- verifica independent dacă o modificare funcționează;
- explică soluția proprie fără să depindă exclusiv de cod generat.

## 4. Cerințe pedagogice

1. Se predă câte un concept principal într-o lecție.
2. Lecția pornește de la problemă, continuă cu termenii și modelul mental și apoi cu aplicarea practică.
3. Agentul nu generează aplicația completă la început și nu oferă soluții complete fără participarea utilizatorului.
4. Fragmentele de cod sunt scurte, explicate și folosite doar pentru clarificare, debugging sau la cererea utilizatorului.
5. Utilizatorul editează aplicația și aplică conceptul într-un fișier relevant.
6. Lecția avansează numai după ce utilizatorul a aplicat și verificat conceptul.
7. Erorile sunt tratate ca exerciții de diagnosticare: se citește eroarea, se formulează o ipoteză, se face o modificare și se verifică rezultatul.
8. Agentul leagă lecțiile noi de conceptele deja înțelese.
9. Termenii noi sunt definiți înainte să fie utilizați ca presupuneri cunoscute.
10. JavaScriptul necesar este introdus în contextul React, nu într-un curs paralel complet despre JavaScript.
11. Conceptele avansate nu sunt introduse înainte ca fundamentele să fie aplicate.
12. Nu se împovărează utilizatorul cu prea multe concepte simultan.

## 5. Curriculum

### 5.1. Pregătire web și JavaScript

- HTML de bază și structura unei pagini.
- CSS de bază și stilizare.
- browser, DOM și relația dintre HTML și JavaScript.
- Node.js, npm și terminalul.
- Vite și pornirea unui proiect React.
- JavaScript modern:
  - variabile și constante;
  - tipuri și valori;
  - funcții și funcții arrow;
  - obiecte și array-uri;
  - proprietăți, metode și destructuring;
  - spread și rest;
  - module și export/import;
  - operatori și operatorul ternar;
  - promisiuni și conceptul de asincron.

### 5.2. Bazele React

- ce este React și ce probleme rezolvă;
- componentă;
- JSX;
- element și render;
- aplicația și arborele de componente;
- props;
- children;
- importuri și exporturi;
- re-render;
- evenimente;
- state;
- actualizarea state-ului;
- lifting state up;
- derivarea datelor din state;
- liste și keys;
- randare condiționată;
- CSS în React.

### 5.3. Hook-uri și ciclul de viață

- regulile Hooks;
- `useState`;
- actualizări bazate pe valoarea precedentă;
- `useEffect`;
- execuția efectelor după render;
- matricea de dependențe;
- cleanup;
- `useRef`;
- `useMemo`;
- `useCallback`;
- hook-uri personalizate.

### 5.4. Date și navigare

- `Promise` și `async/await`;
- `fetch`;
- stările loading, success și error;
- tratarea erorilor;
- Context API;
- prop drilling;
- routing;
- pagini și layout-uri;
- parametri de rută;
- query strings;
- formulare controlate și necontrolate;
- validare.

### 5.5. Aplicații mai mari

- organizarea componentelor;
- separarea UI, logicii și datelor;
- arhitectură incrementală;
- accesibilitate;
- design responsive;
- stări globale;
- localStorage;
- tratarea erorilor în UI;
- optimizări de bază;
- fluxul de build și deployment.

### 5.6. Testare și QA

- teste unitare, de componentă și de integrare;
- Vitest;
- React Testing Library;
- selectorii accesibili;
- simularea evenimentelor;
- mock-uri pentru servicii HTTP;
- stări loading, success, error și empty;
- assertions;
- fixture-uri;
- cazuri limită;
- regresie.

## 6. Formatul lecțiilor

Fiecare lecție trebuie să conțină:

- scopul lecției;
- termenii noi;
- explicația în limbaj accesibil;
- legătura cu concepte învățate anterior;
- un exercițiu mic;
- un mod concret de verificare;
- una sau mai multe întrebări de reflecție;
- checklist-ul cunoștințelor aplicate;
- următorul pas.

## 7. Modul de lucru al agentului

1. Agentul stabilește un obiectiv unic pentru lecție.
2. Agentul explică termenii noi și mentalitatea necesară.
3. Agentul compară cu Java numai când comparația clarifică comportamentul.
4. Agentul propune un exercițiu mic și specific.
5. Utilizatorul editează fișierele și poate cere indicii în orice moment.
6. Agentul verifică codul modificat și rezultatul în aplicație.
7. Agentul explică problema observată și oferă feedback specific.
8. Agentul rula sau sugerează cea mai mică verificare relevantă.
9. Conceptul este marcat ca înțeles numai după aplicare și verificare.

## 8. Cerințe tehnice inițiale

- React cu Typescript.
- Vite ca toolchain inițial.
- npm ca gestiune a pachetelor.
- ESLint pentru verificarea codului.
- Vitest și React Testing Library pentru testare.
- CSS modern.
- Evitarea bibliotecilor UI în lecțiile fundamentale.

## 9. Conținuturi excluse din faza inițială

Nu sunt necesare în lecțiile fundamentale:

- TypeScript;
- Redux sau alte biblioteci externe de stări globale;
- Next.js sau alte metaframework-uri;
- server-side rendering;
- GraphQL;
- infrastructure de backend completă;
- microfrontend-uri;
- optimizări avansate.

Aceste concepte pot fi introduse într-o etapă viitoare numai după consolidarea fundamentelor.

## 10. Criterii de acceptanță

- Utilizatorul poate explica și aplica independent fiecare concept din curriculum.
- Utilizatorul poate construi o aplicație React care include componente, props, state, evenimente, formulare, date asincrone, navigare sau context și teste.
- Codul poate fi construit și testat cu comenzi documentate.
- Agentul nu declară o lecție finalizată în lipsa unei verificări concrete.
- Agentul nu generează toată aplicația într-o singură intervenție.
- Structura aplicației permite revenirea la lecții anterioare.
- `AGENTS.md` este singura sursă completă de convenții ale proiectului.
- `.github/copilot-instructions.md` conține numai o referință către `AGENTS.md`.
- `docs/requirements.md` rămâne în limba română.
- Instrucțiunile agentului și `README.md` rămân în limba engleză.

## 11. Restricții

- Nu se presupune că utilizatorul cunosc JavaScript înainte de lecțiile introductive.
- Nu se avansează la concepte noi atunci când un fundamente nu este aplicat.
- Nu se schimbă mai multe direcții tehnice într-o singură lecție fără o cauză didactică clară.
- Nu se adaugă dependențe în afara cerințelor lecției curente.
- Nu se rescrie codul existent fără ca utilizatorul să înțeleagă modificarea.
- Nu se ignoră erorile; ele trebuie investigate și explicate.
