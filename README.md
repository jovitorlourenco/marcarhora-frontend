# MarcarHora - Frontend (Vite + React)

## Rodando localmente
```bash
cp .env.example .env
npm install
npm run dev
```
- Abra: http://localhost:5173/barbearia123

## Variáveis de ambiente
- `VITE_API_URL` (ex: http://localhost:3000/api ou sua API no Render)

## Build para produção
```bash
npm run build
npm run preview
```

## Deploy
- Vercel: crie projeto e defina `VITE_API_URL` nas variáveis do projeto