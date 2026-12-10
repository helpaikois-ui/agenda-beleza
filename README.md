# Agenda de beleza

App web de agenda para manicure, nail designer, cabeleireira, lash e trancista.
Login por e-mail e senha (Supabase Auth). Os dados de cada pessoa ficam na tabela
`agenda_beleza`, protegida por RLS: cada conta só lê e grava a própria linha.

- `index.html`: o app inteiro.
- `config.js`: endereço do Supabase e chave **pública** (publishable). Nunca coloque chave secreta aqui.
- `supabase.js`: biblioteca supabase-js 2.118.0 (MIT).
