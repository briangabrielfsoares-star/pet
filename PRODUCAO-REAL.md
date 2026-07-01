# Como transformar este site em sistema real

Esta versão salva dados no navegador com `localStorage`. Isso é bom para demonstração, mas não é banco de dados real.

Para lançar profissionalmente, o ideal é conectar:

## Opção simples
- Front-end: estes arquivos HTML/CSS/JS
- Banco: Firebase Firestore ou Supabase
- Login admin: Firebase Auth ou Supabase Auth
- Upload de imagens: Firebase Storage ou Supabase Storage

## O que precisa mudar
1. Remover a senha visível `pet2026` do HTML.
2. Criar login real para administrador.
3. Salvar serviços, agenda, catálogo, clientes, promoções e galeria no banco.
4. Salvar imagens em storage, não em base64 no navegador.
5. Adicionar regras de segurança para só o admin editar.

## Estrutura de banco sugerida
- settings/site
- services/{id}
- catalog/{id}
- schedule/{id}
- clients/{id}
- promos/{id}
- gallery/{id}

## Publicação gratuita para demo
Pode publicar estático em Netlify, Vercel ou GitHub Pages.

## Atenção
Não use senha exposta no HTML em projeto real. Qualquer pessoa consegue ver o código da página.
