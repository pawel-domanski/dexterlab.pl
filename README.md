# AI od Zera - Landing Page

Nowoczesna, responsywna strona one-page dla projektu "AI od Zera", zbudowana w Next.js 14 z TypeScript, Tailwind CSS, Framer Motion i efektem Glassmorphism.

## 🚀 Szybki start

### Wymagania
- Node.js 18+ 
- npm lub yarn

### Instalacja

1. Zainstaluj zależności:
```bash
npm install
```

2. Umieść logo w folderze `public/images/`:
   - Plik: `DexterLab.webp`

3. Uruchom serwer deweloperski:
```bash
npm run dev
```

4. Otwórz [http://localhost:3000](http://localhost:3000) w przeglądarce.

## 📁 Struktura projektu

```
dexterlab_site/
├── app/
│   ├── layout.tsx          # Główny layout z metadanymi
│   ├── page.tsx             # Strona główna
│   └── globals.css          # Globalne style Tailwind + Glassmorphism
├── components/
│   ├── Navbar.tsx           # Nawigacja z logo
│   ├── HeroSectionAI.tsx    # Hero z typing effect
│   ├── TargetAudienceSectionAI.tsx  # Sekcja "Dla kogo"
│   ├── ProductsSection.tsx   # Sekcja produktów (kursy, książki)
│   ├── AboutSectionAI.tsx   # O mnie / DexterLab
│   ├── NewsletterSection.tsx # Formularz newsletter
│   ├── FAQSectionAI.tsx      # FAQ z accordion
│   ├── CTASectionAI.tsx     # Wezwanie do działania
│   └── FooterAI.tsx         # Stopka
├── public/
│   ├── images/
│   │   └── DexterLab.webp  # Logo (wymagane)
│   └── images/              # Obrazy produktów
├── tailwind.config.ts       # Konfiguracja Tailwind
├── tsconfig.json            # Konfiguracja TypeScript
└── package.json
```

## 🎨 Styl wizualny

### Paleta kolorów

- **Primary (Główny)**: `#F28C05` (Pomarańczowy - główny akcent)
- **Secondary (Drugorzędny)**: `#10B981` (Zielony)
- **Accent (Akcent)**: `#3B82F6` (Niebieski)
- **Background**: `#FFFFFF` / `#F8FAFC` (Bardzo jasny szary)
- **Text**: `#1E293B` / `#64748B`

### Typografia

- **Tytuły**: Montserrat (Google Fonts)
- **Treść**: Inter (Google Fonts)

### Glassmorphism

Projekt wykorzystuje efekt glassmorphism:
- `.glass` - klasyczna karta z efektem szkła
- `.glass-dark` - wersja z ciemniejszym tłem
- Backdrop blur i półprzezroczyste tła

### Wytyczne UI

- **Przyciski**: Zaokrąglone (`border-radius: 999px`), z efektami hover
- **Karty**: Zaokrąglone (`border-radius: 1rem`), z glassmorphism
- **Odstępy**: Dużo white space, sekcje z paddingiem `py-16 md:py-24 lg:py-32`
- **Cienie**: Lekkie (`shadow-lg`), intensywniejsze przy hover (`shadow-2xl`)

## ✨ Animacje

Projekt wykorzystuje **Framer Motion** do animacji:

1. **Typing Effect** - animowane słowo w hero (zarabiać → pracować → tworzyć → oszczędzać)
2. **Fade-in przy scrollowaniu** - sekcje pojawiają się płynnie przy przewijaniu
3. **Hover efekty na kartach** - transformacje, zmiana kolorów, cienie
4. **Pulsowanie ikony CTA** - delikatna animacja przyciągająca uwagę
5. **FAQ accordion** - płynne rozwijanie/zwijanie sekcji

## 🖼️ Obrazy

### Wymagane pliki:

1. **Logo**: `public/images/DexterLab.webp`
   - Jeśli logo nie istnieje, wyświetli się fallback z tekstem "AI"

2. **Obrazy produktów** (opcjonalne, ale zalecane):
   - `public/images/kurs-ai-podstawy.jpg`
   - `public/images/kurs-zarabianie.jpg`
   - `public/images/ksiazka-ai.jpg`
   - Jeśli obrazy nie istnieją, wyświetlą się placeholdery z ikonami

## 📝 Dostosowywanie treści

Wszystkie teksty znajdują się w odpowiednich komponentach sekcji:

- **Hero hasło**: `components/HeroSectionAI.tsx`
- **Dla kogo**: `components/TargetAudienceSectionAI.tsx`
- **Produkty**: `components/ProductsSection.tsx` (tablica `products`)
- **O mnie**: `components/AboutSectionAI.tsx`
- **FAQ**: `components/FAQSectionAI.tsx` (tablica `faqs`)
- **Kontakt**: `components/FooterAI.tsx`

## 🔧 Funkcjonalności

### Newsletter Formularz

Formularz newsletter w `components/NewsletterSection.tsx` wymaga integracji z API. 
Aktualnie loguje email do konsoli. Zaktualizuj funkcję `handleSubmit` aby połączyć z Twoim backendem.

### Typing Effect

Animowane słowo w hero automatycznie zmienia się między:
- zarabiać
- pracować
- tworzyć
- oszczędzać

Możesz dostosować słowa w `components/HeroSectionAI.tsx` (tablica `typingWords`).

## 🚢 Deployment

### Vercel (Rekomendowane)

1. Zainstaluj [Vercel CLI](https://vercel.com/cli)
2. Uruchom:
```bash
vercel
```

### Inne platformy

```bash
npm run build
npm start
```

Pliki produkcyjne znajdziesz w folderze `.next/`.

## 📚 Dalsze kroki

1. **Dodaj logo** - umieść `DexterLab.webp` w folderze `public/images/`
2. **Dodaj obrazy produktów** - umieść obrazy w `public/images/`
3. **Zintegruj newsletter** - połącz formularz z Twoim API/newsletter service
4. **Dostosuj treści** - edytuj teksty w komponentach
5. **Dodaj rzeczywiste linki** - zaktualizuj href w nawigacji i stopce
6. **SEO** - zaktualizuj metadane w `app/layout.tsx`
7. **Analytics** - dodaj Google Analytics lub inne narzędzie

## 🎯 Sekcje strony

1. **Navbar** - Logo, nawigacja, przycisk CTA
2. **Hero** - Główne hasło z typing effect, subtitle, przyciski CTA
3. **Dla kogo** - 3 karty (Zmiana zawodu, Dodatkowy zarobek, Efektywność)
4. **Moje Produkty** - Kursy i książki z obrazkami
5. **O mnie / DexterLab** - Tekst o projekcie i wartości
6. **Newsletter** - Formularz zapisu na e-mail (lead magnet)
7. **FAQ** - 5 pytań z rozwijanymi odpowiedziami
8. **CTA** - Mocne wezwanie do działania
9. **Footer** - Social media, kontakt, prawa autorskie

## 📄 Licencja

Ten projekt jest własnością AI od Zera / DexterLab.
# dexterlab.pl
