# Simulador de Férias

Aplicação web para simulação de férias nas escalas **14×21** e **4×6**, com validação automática das regras de fracionamento e da **Regra do 1118**.

## Funcionalidades

- Seleção entre as escalas 14×21 e 4×6.
- Configuração dos turnos A, B, C, D e E.
- Simulação de até três períodos de férias.
- Validação de até 30 dias de férias.
- Mínimo de 5 dias por período.
- Exigência de ao menos um período com 14 dias ou mais.
- Saldo congelado durante os dias de férias.
- Calendário anual da escala selecionada.
- Sugestão de três opções próximas às datas informadas pelo usuário.
- Manutenção da quantidade total de dias e da divisão dos períodos nas sugestões.
- Validação da Regra do 1118:
  - escala 14×21: saldo entre −5 e 0;
  - escala 4×6: saldo entre −8 e 0 em dois ciclos consecutivos, totalizando 20 dias.

## Como executar

O sistema não precisa de instalação nem servidor próprio.

1. Baixe ou clone este repositório.
2. Abra o arquivo `index.html` em um navegador moderno.

## Publicação no GitHub Pages

1. Crie um repositório no GitHub.
2. Envie os arquivos deste projeto para a raiz do repositório.
3. Abra **Settings** → **Pages**.
4. Em **Build and deployment**, selecione **Deploy from a branch**.
5. Escolha a branch `main` e a pasta `/ (root)`.
6. Clique em **Save**.

Após a publicação, o endereço normalmente seguirá o formato:

`https://seu-usuario.github.io/nome-do-repositorio/`

## Estrutura

```text
simulador-ferias/
├── index.html
├── README.md
└── .nojekyll
```

## Observação

Toda a aplicação está concentrada no arquivo `index.html`, incluindo estrutura, estilos e lógica de funcionamento. Isso facilita a publicação e a manutenção inicial do projeto.
