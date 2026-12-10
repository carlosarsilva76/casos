# Casos Clínicos · Dentalsaúde

Instruções para o Claude Code trabalhar nesta app, no Mac ou numa sessão na cloud.
Atenção: este repositório é público e é servido pelo GitHub Pages. Nada de chaves secretas, palavras-passe, emails pessoais ou dados de doentes aqui.

## O que é
App web (uma só página, sem build) para os casos clínicos das clínicas de **Paredes** e **Póvoa de Lanhoso**.
Cada caso é identificado pelo **ID do doente no software SMD** (nome opcional) e guarda: estudo inicial, plano de tratamento (etapas), proposta, apresentação (Keynote/PowerPoint/PDF), plano de pagamento (prestações), aceite assinado, RX/fotos, controlo periódico e diário de discussão entre médicos.
Publicada em https://carlosarsilva76.github.io/casos/ — o que entra no ramo `main` fica online em 1–2 minutos.

## Com quem falas
O dono (Carlos) não é programador. Responder em português de Portugal, explicar em linguagem simples, sem jargão.
Antes de enviar (push) para o `main`, mostrar o que muda e pedir OK: enviar = publicar para os médicos.

## Ficheiros
- `index.html` — a app inteira (HTML + CSS + JS). Login com email/palavra-passe (Supabase Auth).
- `manifest.json` + `icon-*.png`, `apple-touch-icon.png`, `favicon-32.png` — ícone da app.
- Fora do repositório (pasta `Casos_clinicos/10_12_2026` no Mac): `supabase_casos.sql`, `cas-lembretes.ts`, `agendar_lembretes.sql`, `LEIA-ME.md`.

## Supabase (partilhado com outras apps da Dentalsaúde)
- Tabelas desta app: `cas_medicos`, `cas_casos`, `cas_etapas`, `cas_pagamentos`, `cas_documentos`, `cas_notas`, `cas_partilhas`, `cas_config`; bucket **privado** `casos` (pasta = id do caso).
- Funções SQL: `cas_pode_ver`, `cas_pode_editar`, `cas_adicionar_medico`, `cas_marcar_controlo`, `cas_controlo_feito`. Edge Function `cas-lembretes` (emails diários via Resend, agendada com pg_cron).
- Acesso: só quem está em `cas_medicos` e ativo. As contas das apps de stock/caixa não entram.
- A chave no `index.html` é a pública (publishable); é normal estar lá.
- **Nunca** alterar tabelas de outras apps (`imp_*`, `stk_*`, App de faturação…). Alterações de SQL: escrever o script e pedir ao Carlos para o correr no painel do Supabase.

## Aspeto
- Pensada para telemóvel; coluna central de 560px em ecrãs largos.
- Cores: verde-noite `#0E2A2C`/`#173E41`, principal `#1F7A75`, apoio `#49B3A7`. Vermelho/amarelo só para atrasos e prazos.
- Letras: Fraunces (títulos) e Outfit (texto).

## Como testar sem mexer nos dados reais
Não há dados de teste no Supabase. Copiar `index.html` para uma pasta temporária, trocar
`import { createClient } from 'https://esm.sh/@supabase/supabase-js@2';` por um cliente falso com dados fictícios, e servir com `python3 -m http.server`. Nunca carregar em botões que gravem dados na app real.

## Depois de cada alteração publicada
Abrir o site com `?v=<data>` para fugir à cache e confirmar que abre sem erros na consola.
