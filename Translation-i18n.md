# 🌐 Internationalization (i18n) with Next.js

This project uses [`next-i18next`](https://github.com/i18next/next-i18next) to manage localization and multiple languages in a Next.js application. Below is a guide to help you understand and work with i18n in this codebase.

---

## ✅ Installed Packages

```bash
npm install next-i18next react-i18next i18next
```

---

## 📁 Translation File Structure

Translations are stored per language under the `public/locales` directory.
All file names will follow the correct atomic component naming convention.
```
public/
└── locales/
    ├── en/
    │   └── common.json
    └── it/
        └── common.json
```

### Example `common.json`

**`public/locales/en/common.json`**
```json
{
  "welcome": "Welcome to the app!"
}
```

**`public/locales/it/common.json`**
```json
{
  "welcome": "Benvenuto nell'app!"
}
```

---

## ⚙️ Configuration

### 1. `next-i18next.config.js`

```js
module.exports = {
  i18n: {
    defaultLocale: 'en',
    locales: ['en', 'it'],
  },
};
```

### 2. `next.config.js`

```js
const { i18n } = require('./next-i18next.config');

module.exports = {
  i18n,
  // other settings...
};
```

---

## 🧠 Usage in React Components

Always import `useTranslation` from `next-i18next` (not from `react-i18next`):

```js
import { useTranslation } from 'next-i18next';

export default function Home() {
  const { t } = useTranslation('common');

  return <h1>{t('welcome')}</h1>;
}
```

---

## 📦 Server-Side Support (SSG/SSR)

In pages using translations, add `getStaticProps` or `getServerSideProps`:

```js
import { serverSideTranslations } from 'next-i18next/serverSideTranslations';

export async function getStaticProps({ locale }) {
  return {
    props: {
      ...(await serverSideTranslations(locale, ['common'])),
    },
  };
}
```
---

## 📄 Main Components

- `appWithTranslation` is applied in `_app.js` to initialize i18n:

```js
// pages/_app.js
import { appWithTranslation } from 'next-i18next';

function MyApp({ Component, pageProps }) {
  return <Component {...pageProps} />;
}

export default appWithTranslation(MyApp);
```

---

## 🧪 Debugging

If you see the error:
```
react-i18next:: useTranslation: You will need to pass in an i18next instance...
```
Make sure you're importing `useTranslation` from `next-i18next` and using `appWithTranslation` correctly.

---

## ✅ Best Practices

- Use a single namespace per page or section (e.g., `common`)
- Keep translation keys clear and structured
- Commit translation file updates with meaningful messages
- Use a JSON linter to avoid formatting issues

---

For questions or help, reach out to Cesare 👨‍💻
