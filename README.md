# DEM Construtora — site em React

Site institucional responsivo em React + Vite, adaptado da referência visual e com a identidade em vermelho `#9A141F`.

## Executar
Requer Node.js 18+.
```bash
npm install
npm run dev
```
Abra o endereço local exibido pelo Vite (normalmente http://localhost:5173).

## Gerar versão de produção
```bash
npm run build
npm run preview
```

## Personalização importante
- Conteúdo e seções: `src/main.jsx`
- Cores, animações e responsividade: `src/styles.css`
- Logo usada no cabeçalho e favicon: `public/dem-logo.jpg`
- Imagens ilustrativas estão em URLs do Unsplash e podem ser trocadas pelas fotos reais da construtora.
- Instagram já aponta para `https://www.instagram.com/dem_construtora/`.
- Os links de WhatsApp e Facebook estão como destinos provisórios para a seção de contato; substitua quando os endereços oficiais forem informados.
- Os números 2.800+ e 260+ foram mantidos da versão de referência e devem ser confirmados/substituídos pelos dados reais.
- O formulário apresenta confirmação demonstrativa no navegador; para receber mensagens, conecte-o a um backend ou serviço de formulários.


## Deploy na Vercel
- Framework Preset: Vite
- Build Command: `npm run build`
- Output Directory: `dist`
- Install Command: `npm install`

O script de build chama o Vite pelo Node diretamente para contornar problemas de permissão no executável `node_modules/.bin/vite` em ambientes Linux. Não envie `node_modules` ao Git.
