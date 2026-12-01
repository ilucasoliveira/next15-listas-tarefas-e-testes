# Lista de Tarefas — Next.js 15 com CI/CD

Projeto educacional de lista de tarefas, desenvolvido com Next.js 15 (App Router), React 19, TypeScript, Jest e React Testing Library. A aplicação apresenta tarefas simuladas, permite adicionar novos itens e exibe a quantidade atual de tarefas. Os dados permanecem em memória e são reiniciados ao recarregar a página.

**Site previsto:** <https://ilucasoliveira.github.io/next15-lista-tarefas-cicd/> (disponível somente após o primeiro deploy bem-sucedido; ajuste o endereço se usar outro nome de repositório).

**Pipeline:** GitHub Actions — lint, testes, build estático e publicação no GitHub Pages.

## Tecnologias e requisitos

- Node.js 22 (veja `.nvmrc`) e npm
- Next.js 15, React 19 e TypeScript
- ESLint com regras recomendadas do Next.js e TypeScript
- Jest e React Testing Library
- GitHub Actions e GitHub Pages

## Preparação inicial desta entrega

O ESLint foi acrescentado ao `package.json`. Como o ambiente que preparou o ZIP não conseguiu acessar o registro npm, o `package-lock.json` original ainda precisa ser atualizado **uma única vez antes de enviar ao GitHub**. Na raiz do projeto:

```bash
npm install
npm ci
npm run lint
npm run test
npm run build
```

Versione o `package-lock.json` atualizado junto com o projeto. Não exclua o lockfile nem troque `npm ci` por `npm install` no workflow para contornar falhas de sincronização.

## Execução local após a preparação

```bash
npm ci
npm run dev
```

Acesse <http://localhost:3000>.

| Comando | Finalidade |
| --- | --- |
| `npm run lint` | Valida código com ESLint, incluindo os testes |
| `npm run test` | Executa testes unitários em Jest |
| `npm run test:watch` | Executa testes durante alterações |
| `npm run test:coverage` | Gera relatório de cobertura |
| `npm run typecheck` | Gera tipos das rotas e verifica TypeScript |
| `npm run build` | Gera site estático em `out/` |

A exportação estática não requer servidor Next.js em produção. Para visualizar `out/` localmente, use um servidor de arquivos estáticos (por exemplo, `python -m http.server 3000 --directory out`, se Python estiver instalado). O comando `next start` não se aplica ao modo de exportação estática.

## Pipeline CI/CD

O workflow está em `.github/workflows/main.yml`.

| Evento | CI (lint, testes, build) | CD (publicação) |
| --- | --- | --- |
| Push em `main` | Sim | Somente se CI passar |
| Pull request para `main` | Sim | Não |
| Push em outras branches sem PR | Não | Não |

O job `ci` baixa o código, configura Node.js 22 com cache npm, instala dependências via `npm ci`, executa lint e testes e compila a aplicação. Também verifica a existência da exportação e envia `out/` como artefato apenas em push na branch principal.

O job `deploy` depende de `ci` (`needs: ci`) e publica exatamente o artefato já validado no ambiente `github-pages`. Não publica pull requests ou builds que falharam. O caminho base é configurado com o nome do repositório para servir corretamente arquivos CSS e JavaScript em um site de projeto do GitHub Pages (`/<repositorio>/`). A configuração pressupõe um repositório de projeto comum, não um domínio personalizado ou o repositório especial `<usuario>.github.io`.

## Segurança e secrets

- O GitHub fornece `GITHUB_TOKEN` automaticamente a cada execução; não crie um secret manual com esse nome. O deploy utiliza `${{ secrets.GITHUB_TOKEN }}`.
- O CI possui apenas `contents: read`; permissões de publicação (`pages: write`, `id-token: write`) são restritas ao job de deploy.
- O checkout não persiste as credenciais no Git.
- `.gitignore` exclui dependências, builds, cobertura e arquivos `.env*` (exceto um eventual `.env.example` sem valores reais).
- `NEXT_PUBLIC_BASE_PATH` é configuração pública do build, não uma credencial. Nunca coloque secrets em variáveis `NEXT_PUBLIC_*`.
- Não há API externa ou banco de dados nesta aplicação; não são necessários tokens de terceiros.
- Verifique avisos de dependências com `npm audit` e `npm audit --omit=dev`. O Next.js foi mantido na versão original 15.5.29, assim como o override de PostCSS; a segurança atual da árvore não foi verificada neste ambiente.

## Publicação no GitHub

1. Crie um repositório público vazio chamado `next15-lista-tarefas-cicd` (sem README, licença ou .gitignore inicial).
2. Em **Settings → Pages → Build and deployment → Source**, selecione **GitHub Actions**.
3. Execute a preparação inicial descrita acima, confirme que lint, testes e build passaram e, em seguida, na raiz do projeto execute:

```bash
git init
git add .
git commit -m "feat: configura CI/CD com GitHub Actions e Pages"
git branch -M main
git remote add origin https://github.com/ilucasoliveira/next15-lista-tarefas-cicd.git
git push -u origin main
```

Se escolher outra conta ou repositório, ajuste os endereços deste README e do comando `git remote add origin` antes do commit.

4. Na aba **Actions**, abra o workflow **CI/CD - Next.js e GitHub Pages** e confira os dois jobs verdes. Se o primeiro push ocorreu antes de habilitar Pages, habilite-o e use **Re-run all jobs** na execução ou faça um novo push.
5. Abra o endereço informado pelo job de deploy e confirme que a aplicação abre corretamente, adiciona uma tarefa e atualiza o contador.
6. Confirme o link no início deste README e capture a tela do histórico real da aba Actions para a entrega. Se o endereço for diferente, atualize o README e faça novo commit/push.

## Estrutura

```text
.github/workflows/main.yml  # CI e CD
__tests__/                 # cinco arquivos de testes
app/                       # páginas, layout e CSS
components/                # formulário e painel de tarefas
hooks/                     # contador de tarefas
lib/                       # dados simulados
types/                     # tipos TypeScript
public/                    # arquivos públicos
eslint.config.mjs           # ESLint
next.config.ts              # configuração da exportação
package.json               # scripts e dependências
package-lock.json          # lockfile (atualizar antes do primeiro push)
.gitignore                 # exclusões de versionamento
```

## Testes existentes

| Arquivo | Cobertura funcional |
| --- | --- |
| `NovaTarefa.test.tsx` | Formulário controlado, validação e submissão |
| `PainelDeTarefas.test.tsx` | Lista, contador, inclusão e estado vazio |
| `page.test.tsx` | Elemento React retornado pela página assíncrona |
| `tarefas.test.ts` | Dados simulados e cópias independentes |
| `useContadorDeTarefas.test.ts` | Contagem e atualização do hook |

O teste da página aguarda `Page()` e testa o elemento retornado; não é um teste de integração do runtime de Server Components. Para produção, testes E2E complementariam essa cobertura.

## Referências

- [Next.js 15 — Static Exports](https://nextjs.org/docs/15/app/guides/static-exports)
- [Next.js 15 — ESLint](https://nextjs.org/docs/15/app/api-reference/config/eslint)
- [GitHub — Workflows personalizados do GitHub Pages](https://docs.github.com/pt/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)
