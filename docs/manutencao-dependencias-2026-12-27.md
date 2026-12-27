# Manutenção de dependências, 27/12/2026

Base `41a7eb9cef3e056a0ee253e86e58507228576fbd`; lote congelado no registry às 06h21 BRT. 27 componentes Radix UI + TanStack Query 5.108.10 → 5.108.11 + next-themes 0.3.0 → 0.4.6 + eslint-plugin-react-refresh 0.4.26 → 0.5.8 (30 atualizações). Sem mudança de geração React/Vite/Tailwind, código funcional, dados ou regras de publicação. `package-lock.json` é a fonte de instalação do CI (npm ci), não o legado bun.lockb.

## Análise dos dois pacotes pre-1.0
- next-themes 0.4.6 declara peers React/ReactDOM 18 compatíveis; a única chamada é useTheme no wrapper Sonner, com fallback system. A função de alternar tema da aplicação usa diretamente localStorage e classList; fluxo real testado, inclusive recarga. Não há ThemeProvider ativo.
- eslint-plugin-react-refresh 0.5.8 declara peer ESLint ^9 || ^10 e mantém export default, regra only-export-components e opção allowConstantExport já utilizada. A configuração atual executa sem adaptação, mesmos 7 avisos e 0 erros. Não foi necessário reduzir regra. As mudanças pre-1.0 foram aceitas somente após validação completa.

## Evidência independente
- 98 blobs reconstruídos com SHA Git confirmado, inclusive imagens. Node 24.24.0/npm 11.21.3; npm ci, npm ls, npm audit zero, lint (0 erros, 7 avisos preexistentes), tsc --noEmit -p tsconfig.app.json, build baseline/candidato OK. Warning CSS @import preexistente, não alterado.
- Chromium 161.0.8219.4, quatro execuções (desktop 1440x1000 e mobile 390x844, base/candidato), dez seções e cinco imagens carregadas, menu, checklist por teclado e mouse, persistência após recarregar, reiniciar, tema escuro e persistência, cópia de tipo do processo e modelo de ofício. Observações idênticas, zero pageerrors/warnings. Rede externa bloqueada, localStorage temporário. Capturas iniciais byte-idênticas: desktop 6fd15e7ec531c6cc68b91993c78320b3ed5124b00cd021a13d15baab37bfffff, mobile e17df62fd43001dc99218b39040efb2a07afbc68c435619a30d47b324ba27ef5.
- JS gzip 135,69 → 135,73 kB (+0,04 kB), CSS idêntico 12,52 kB. Lock 448 → 429 registros (19 duplicatas transitivas Radix eliminadas). Nenhuma dependência alheia ao lote mudou.
- Sem promessa de ganho perceptível. Rollback: reverter o commit de manutenção; manter gate e configurações originais. GitHub Actions observado separadamente; validação local não é execução remota.
