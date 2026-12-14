# Festivite — Formulário de Criação de Convite

Aplicação front-end estática que implementa um formulário completo e estilizado para criação e personalização de convites digitais de eventos.

## Captura de Tela

![Interface do formulário de criação de convite Festivite](docs/preview.png)

## Funcionalidades

- **Dados do Evento**: Campos para título, datas e horários de início e término, tipo de evento (presencial ou online), local ou link e descrição.
- **Personalização Visual**: Seletor de paleta de cores principais, grade de escolha de tema ilustrativo (aniversário, infantil, formatura, casamento, entre outros), alternância de estilo (claro/escuro) e área de upload para foto de capa.
- **Dados de Contato e Termos**: Campos para informações do organizador e caixas de seleção para aceite de termos e preferências de comunicação.

## Estrutura de Arquivos

| Caminho | Descrição |
| :--- | :--- |
| `index.html` | Estrutura HTML semântica do formulário dividida em painel lateral de apresentação e área principal de preenchimento. |
| `styles/index.css` | Ponto de entrada CSS que importa a configuração global, layout, formulário e campos. |
| `styles/global.css` | Variáveis de tema (cores, fontes e espaçamentos) e regras de reset. |
| `styles/layout.css` | Definição da grade principal em duas colunas (painel fixo à esquerda e conteúdo rolável à direita). |
| `styles/forms.css` | Estilização dos agrupamentos (`fieldset`) e legendas do formulário. |
| `styles/fields/` | Módulos CSS específicos para cada tipo de controle: `input.css`, `radio.css`, `checkbox.css`, `theme.css`, `droparea.css`, `button.css` e `index.css`. |
| `assets/` | Logotipo, imagem de fundo lateral, ícones vetoriais da interface e miniaturas dos temas de convite (`assets/pngs/`). |

## Tecnologias Utilizadas

- HTML5
- CSS3 (arquitetura modular com CSS Custom Properties)

## Como Executar

1. Clone o repositório:

```bash
git clone https://github.com/LeonardoPick/Convite.git
```

2. Abra o arquivo `index.html` no navegador ou sirva a pasta localmente:

```bash
python -m http.server 8080
```
