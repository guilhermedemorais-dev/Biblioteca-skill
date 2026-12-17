# Request — Universal Request Framework (URF)

Framework universal para transformar intenções informais em solicitações claras e executáveis usando I.C.E.R.A.V.E. e descoberta adaptativa.

## Instalação no Codex Desktop

### Linux / macOS

Na raiz do repositório Biblioteca-skill:

```bash
mkdir -p ~/.agents/skills/request
cp skills/request/SKILL.md ~/.agents/skills/request/SKILL.md
```

### Windows PowerShell

Na raiz do repositório:

```powershell
New-Item -ItemType Directory -Force "$HOME\\.agents\\skills\\request"
Copy-Item ".\\skills\\request\\SKILL.md" "$HOME\\.agents\\skills\\request\\SKILL.md" -Force
```

Depois, reinicie o Codex Desktop ou abra uma nova sessão.

## Como invocar

No Codex Desktop, digite:

```text
$request
```

Em seguida, escreva sua intenção naturalmente. Não precisa preparar um prompt nem preencher formulário.

No ChatGPT, use `@Request` para selecionar a Skill/plugin quando a menção estiver disponível.

> `/request` é o nome conceitual do fluxo. Não é um comando slash nativo registrado automaticamente pelo Codex.

## Modos de uso

- **Modo livre:** converse normalmente; a Skill não deve interferir em tarefas comuns.
- **Descoberta guiada:** invoque `$request` no Codex ou `@Request` no ChatGPT. O agente conduz perguntas adaptativas e pesquisa quando útil.

## Método I.C.E.R.A.V.E.

- **I — Intenção:** o que deseja alcançar?
- **C — Contexto:** qual é a situação atual?
- **E — Expectativa:** qual resultado espera?
- **R — Restrições:** quais limites e condições existem?
- **A — Análise:** o que precisa ser investigado?
- **V — Validação:** como comprovar que está correto?
- **E — Entrega:** o que deverá ser produzido?

Os componentes não são um questionário fixo. O agente pergunta somente o que for relevante, uma pergunta por vez.

## Autonomia do usuário

O URF termina ao entregar a solicitação estruturada. Não escolhe o destino nem executa o trabalho. Você decide se copia o resultado como prompt, usa o Codex `/plan`, encaminha a outro agente ou faz outra coisa.

## Atualização

Faça pull da Biblioteca-skill e repita o comando de cópia correspondente ao seu sistema operacional.
