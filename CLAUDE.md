# Kami

Plataforma SaaS de gestão de restaurantes. O objectivo é desenhar **todas as telas da aplicação** — página pública e pedidos do cliente (online e na mesa), back-office (do login às configurações) e administração da plataforma — e não apenas o design system.

## Ficheiros de referência

- `README-KAMI.md` — requisitos aprovados. Pontos "Por definir" não são requisitos.
- `kami-design-system-v2.html` — design system e telas actuais. É aqui que se trabalha.
- `COMPONENTES.md` — **catálogo de todos os componentes e das suas classes**. Consultar antes de criar um componente novo, e actualizar sempre que se acrescenta ou altera um.
- `TELAS.md` — índice de telas (ENT, LND, CLI, MES, BO, PLT).
- `kami-theme.css` / `variable-tokens.md` — tokens de cor, raio e tipografia.
- `api/` — API em NestJS + TypeORM (PostgreSQL no Supabase). Modelo de dados e documentação em `api/docs/`; ver `api/README.md`.
- `assets/fotos/` e `assets/js/` — fotos e scripts usados pelas telas, guardados localmente. Imagens novas vão para `assets/fotos/`; não apontar para URLs externos.

## Regras de trabalho

- **Sempre que houver um pedido de design ou alteração de telas, executar primeiro a skill `/frontend-design`** e seguir as suas orientações.

- Editar o `kami-design-system-v2.html` directamente; não publicar o artefacto, salvo pedido.
- Usar só os tokens da paleta Kami e a fonte Nunito.
- Cada tela mobile segue a moldura: cabeçalho branco, indicador "(n) Nome da tela", painel branco. Sem notas explicativas por cima das telas.
- **A interface tem de estar viva.** Quem entra na aplicação deve sentir que o sistema responde: entradas escalonadas, feedback ao toque, contadores e barras que reagem, transições entre estados. Usar a biblioteca **Motion** (`motion`, `animate`/`stagger`) através das directivas partilhadas em `front-end/src/app/directives/` (`kamiEnter`, `kamiBump`). O toolkit só traz micro-transições internas; não tem serviço de animação. Respeitar `prefers-reduced-motion`. Cada tela nova leva animação desde a primeira versão.
- Antes de dar uma tela por concluída, verificar o resultado com uma captura do Chrome em modo headless.

## Estilo das respostas

- **Respostas rotineiras: curtas.** Poucas linhas, directas, para o utilizador perceber depressa e decidir. Sem tabelas nem listas longas, sem repetir o que já foi dito.
- Dizer só o essencial: o que ficou feito, o que falta e a decisão que o utilizador tem de tomar (se houver).
- Detalhar apenas quando o utilizador pedir ou quando o assunto for crítico (segurança, dados, acções irreversíveis).
