# Akadion

**Akadion** este o platformă educațională destinată studenților, profesorilor și administratorilor, concepută pentru a centraliza într-o singură aplicație gestionarea cursurilor, materialelor educaționale și procesului de învățare.

Aplicația urmărește să ofere o experiență simplă și coerentă pentru toate rolurile din sistem, cu accent pe acces rapid la informație, organizarea clară a conținutului și o interfață modernă.

---

## Frontend

Partea de frontend este construită ca o aplicație web modernă, modulară și responsive.

Tehnologiile principale folosite sunt:

* **React**
* **TypeScript**
* **Vite**
* **Tailwind CSS**
* **shadcn/ui**
* **Lucide Icons**
* **TanStack**

Interfața este organizată pe feature-uri și componente reutilizabile, astfel încât diferitele zone ale aplicației să poată fi dezvoltate și întreținute independent.

Structura generală a frontend-ului urmărește separarea logică între:

* componente UI comune;
* pagini și module funcționale;
* tipuri și modele de date;
* utilitare;
* logică de interacțiune cu API-ul.

Exemplu de structură:

```text
src/
├── components/
│   └── ui/
├── features/
├── lib/
├── types/
└── ...
```

Design-ul aplicației este construit în jurul unei identități vizuale unitare, cu:

* carduri rotunjite;
* layout aerisit;
* culori reci și consistente;
* componente interactive reutilizabile;
* navigație adaptată rolului utilizatorului;
* responsive design pentru desktop și dispozitive mobile.

---

## Arhitectura frontend

Frontend-ul comunică cu backend-ul prin request-uri HTTP către API.

În development, aplicația rulează cu **Vite**, iar în mediul containerizat este compilată și livrată prin **Nginx**.

Fluxul general este:

```text
React + TypeScript
        ↓
       Vite
        ↓
      Build
        ↓
       dist
        ↓
      Nginx
        ↓
      Browser
```

Nginx servește aplicația frontend și poate redirecționa request-urile către backend.

```text
Browser
   ↓
Nginx
   ├── /        → Frontend React
   └── /api     → Backend
```

---

## Docker

Aplicația poate fi rulată într-un mediu containerizat folosind **Docker** și **Docker Compose**.

Frontend-ul este construit într-un container separat, iar build-ul React rezultat este servit prin Nginx.

Pentru reconstruirea și pornirea frontend-ului:

```bash
docker compose up -d --build frontend
```

Pentru pornirea întregului proiect:

```bash
docker compose up -d --build
```

---

## Development local

Instalarea dependințelor:

```bash
npm install
```

Pornirea frontend-ului în modul development:

```bash
npm run dev
```

Generarea unui build de producție:

```bash
npm run build
```

---

## Obiectiv

Scopul Akadion este de a oferi o platformă educațională unificată, ușor de utilizat și extensibilă, care să combine gestionarea cursurilor cu instrumente moderne de învățare într-o interfață web coerentă și intuitivă.

Proiectul este dezvoltat modular, astfel încât noi funcționalități și componente să poată fi integrate fără a afecta structura generală a aplicației.
