# Marco.dev - Portfolio Website 🚀

Portfolio professionale per sviluppatore full-stack specializzato in sviluppo web, blockchain e automazione.

## ✨ Caratteristiche

### 🎨 Design e UX
- **Design Responsive**: Ottimizzato per desktop, tablet e mobile
- **Animazioni Smooth**: Animazioni fluide con supporto per `prefers-reduced-motion`
- **Navbar Sticky**: Barra di navigazione fissa durante lo scroll
- **Back to Top Button**: Pulsante per tornare rapidamente in cima

### ⚡ Performance
- **Lazy Loading**: Caricamento ritardato delle immagini
- **Preconnect**: DNS prefetch per CDN esterni
- **Ottimizzazione Risorse**: Script caricati in modo ottimale
- **Codice Pulito**: Minimalista e performante

### 🔍 SEO e Accessibilità
- **Meta Tags Completi**: Description, Open Graph, Twitter Cards
- **Alt Text**: Tutti gli elementi visivi hanno descrizioni alternative
- **Semantic HTML**: Uso corretto di tag semantici (h1, h2, nav, etc.)
- **ARIA Labels**: Etichette per screen readers
- **Accessibilità Movimento**: Rispetto delle preferenze utente per movimento ridotto

### 📱 Sezioni
1. **Hero Section**: Introduzione con foto profilo animata
2. **Tech Stack**: Tecnologie e linguaggi di programmazione
3. **About Me**: Presentazione personale e competenze
4. **Portfolio**: Showcase dei progetti principali
5. **Contact**: Informazioni di contatto e social media
6. **Footer**: Link social e privacy policy

## 🛠️ Tecnologie Utilizzate

- **HTML5**: Struttura semantica
- **CSS3**: Stili moderni con flexbox, animazioni e transizioni
- **JavaScript (Vanilla)**: Funzionalità essenziali senza dipendenze
- **Bootstrap 5.3.3**: Grid system responsive

## 📦 Struttura File

```
marco.dev/
├── index.html              # Pagina principale
├── privacy-policy.html     # Informativa privacy
├── style.css              # Stili CSS principali
├── script.js              # JavaScript funzionalità
├── CNAME                  # Configurazione dominio custom
├── README.md              # Questa documentazione
└── img/                   # Cartella immagini
    ├── io.png            # Foto profilo
    ├── fedev.svg         # Favicon
    ├── *.png             # Loghi tecnologie
    └── *.webp            # Immagini progetti
```

## 🚀 Come Usare

### 1. Personalizzazione Contenuti

#### Aggiorna i tuoi link social in `index.html`:
```html
<!-- Cerca queste righe nel footer -->
<a href="https://github.com/TUOUSERNAME" target="_blank">
<a href="https://linkedin.com/in/TUOUSERNAME" target="_blank">
```

#### Modifica le informazioni personali:
- Email: `marcode.dev@gmail.com`
- Località: `Genoa, Italy`
- Descrizione progetti

### 2. Aggiungere Google Fonts (Opzionale)

Aggiungi nel `<head>` di `index.html`:
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Mulish:wght@400;500;600;700&family=Poppins:wght@400;600;700&family=Roboto:wght@400;500;600;700&display=swap" rel="stylesheet">
```

### 3. Aggiungere Analytics (Opzionale)

Decommenta e configura in `script.js`:
```javascript
// Google Analytics
gtag('config', 'TUO-GA-ID');
```

### 4. Ottimizzare Immagini

Per migliori performance, converti le immagini in formato WebP:
```bash
# Usando cwebp (Google WebP)
cwebp -q 80 immagine.png -o immagine.webp
```

## 🎨 Personalizzare Colori

Cerca e sostituisci in `style.css`:
- `#147efb` - Colore principale (blu)
- `#2d2e32` - Testo scuro
- `#555` - Testo secondario
- `#f9f9f9` - Sfondo sezioni

## 📱 Testing Responsive

Testa il sito su diversi dispositivi:
- Desktop: 1920x1080, 1366x768
- Tablet: iPad (768x1024)
- Mobile: iPhone (375x667), Android (360x640)

## 🔒 Privacy e GDPR

Il sito è conforme GDPR:
- ✅ No cookies
- ✅ No tracciamento utenti
- ✅ No raccolta dati personali
- ✅ Informativa privacy presente

## 📈 Checklist SEO

- [x] Meta title ottimizzato
- [x] Meta description presente
- [x] Open Graph tags
- [x] Twitter Cards
- [x] Alt text su tutte le immagini
- [x] Heading hierarchy corretta (h1 → h2 → h3)
- [x] URL semantici
- [x] Sitemap.xml (da creare se necessario)
- [x] robots.txt (da creare se necessario)

## 🚢 Deploy

### GitHub Pages
1. Carica i file su GitHub repository
2. Vai su Settings → Pages
3. Seleziona branch `main` e cartella `root`
4. Il sito sarà disponibile su `username.github.io/repo-name`

### Custom Domain
1. Aggiungi il tuo dominio nel file `CNAME`
2. Configura i DNS del dominio:
   - Type: `A` → `185.199.108.153`
   - Type: `A` → `185.199.109.153`
   - Type: `A` → `185.199.110.153`
   - Type: `A` → `185.199.111.153`
   - Type: `CNAME` → `username.github.io`

### Netlify
1. Connetti il repository GitHub
2. Build settings: None (sito statico)
3. Deploy automatico ad ogni push

## 🐛 Troubleshooting

### Immagini non si caricano
- Verifica che i percorsi siano corretti (case-sensitive su Linux)
- Controlla che le immagini esistano nella cartella `img/`

### Navbar non sticky
- Verifica che gli stili CSS siano caricati
- Controlla che non ci siano conflitti con Bootstrap

## 📝 To-Do Future

- [ ] Aggiungere sezione Blog
- [ ] Implementare form contatti funzionante
- [ ] Aggiungere pagine progetto individuali
- [ ] Implementare i18n (Italiano/Inglese)
- [ ] Ottimizzare Core Web Vitals

## 📄 Licenza

Questo progetto è personale. Tutti i diritti riservati © 2025 Marco.

## 👤 Contatti

- **Email**: marcode.dev@gmail.com
- **Location**: Genoa, Italy
- **GitHub**: [Il tuo profilo]
- **LinkedIn**: [Il tuo profilo]

---

Made with ❤️ by Marco
