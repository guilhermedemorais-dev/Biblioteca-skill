# Universal Request Framework (URF)

Framework universal para transformar intenções informais em solicitações claras e executáveis, usando o método I.C.E.R.A.V.E. e descoberta adaptativa.

## Instalação no Codex Desktop

### Linux / macOS

Na raiz do repositório Biblioteca-skill:

```bash
mkdir -p ~/.agents/skills/universal-request
cp skills/universal-request/SKILL.md ~/.agents/skills/universal-request/SKILL.md
```

### Windows PowerShell

Na raiz do repositório:

```powershell
New-Item -ItemType Directory -Force "$HOME\.agents\skills\universal-request"
Copy-Item ".\skills\universal-request\SKILL.md" "$HOME\.agents\skills\universal-request\SKILL.md" -Force
```

Depois:

1. Reinicie o Codex Desktop ou abra uma nova sessão.
2. Invoque a Skill digitando `$universal-request` ou selecionando **universal-request** na lista de Skills.
3. Inicie com sua intenção em linguagem natural. Não é necessário preencher um formulário.

> **Nota sobre o comando:** `/request` é o nome conceitual do fluxo. O Codex não registra automaticamente comandos slash personalizados a partir de um `SKILL.md`. A invocação explícita da Skill no Codex é feita pelo identificador `$universal-request` (a interface pode variar conforme a versão).

## Como usar

### Modo livre

Converse normalmente. A Skill não deve interferir em solicitações comuns nem transformar toda interação em entrevista.

### Descoberta guiada

Invoque `$universal-request` e descreva o que deseja, mesmo que a ideia esteja incompleta.

Exemplo:

```text
$universal-request

Quero organizar um negócio de venda de produtos pela internet, mas ainda não sei por onde começar.
```

O agente irá:

1. Identificar sua intenção e o contexto já disponível.
2. Avaliar os sete componentes I.C.E.R.A.V.E.
3. Identificar lacunas que possam alterar o resultado.
4. Fazer perguntas adaptativas, uma por vez.
5. Pesquisar fontes e alternativas quando isso melhorar a decisão.
6. Consolidar uma solicitação estruturada e pronta para uso.

## Método I.C.E.R.A.V.E.

- **I — Intenção:** o que você deseja alcançar?
- **C — Contexto:** qual é a situação atual?
- **E — Expectativa:** qual resultado espera?
- **R — Restrições:** quais limites e condições existem?
- **A — Análise:** o que precisa ser investigado?
- **V — Validação:** como comprovar que está correto?
- **E — Entrega:** o que deverá ser produzido?

Os componentes não são um questionário fixo. O agente pergunta somente o que for relevante.

## Controle do usuário

O URF termina ao entregar a solicitação estruturada. Ele não escolhe o destino nem executa o trabalho.

Depois, você decide se deseja:

- Copiar e utilizar o resultado como prompt.
- Enviar ao Codex Plan Mode.
- Encaminhar para outro agente.
- Revisar ou guardar a solicitação.

O URF não aciona automaticamente `/plan`, `/goal`, ferramentas externas ou ações de execução.

## Arquivos

- `SKILL.md`: instruções completas do workflow.
- Este README: instalação, invocação e utilização.

## Atualização

Para atualizar, faça pull da Biblioteca-skill e repita o comando de cópia correspondente ao seu sistema operacional.
