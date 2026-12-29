# Planejador de Animais de Criação · ARA 5920

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5920/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5920/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Planejador de Animais de Criação logo">

**Agenda de manejo do rebanho e do plantel.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Agenda de manejo do rebanho e do plantel. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Prazo vira número semanal: tarefas do campo restantes divididas pelas semanas do plano. Ajuste o ritmo à estação, nunca pule a tarefa da qual a cultura depende.
- Cuidado animal é rotina tornada visível: água limpa, sombra, pastagem rotacionada, registro de nascimentos e pesos, e veterinário — não aplicativo — para diagnóstico, tratamento e decisões de vacinação.
- Progresso é informação, não pressão: uma semana de campo mais lenta é dado para o plano, e a estação dita o ritmo antes de qualquer prazo. Para decisões de animais, pragas, saúde ou emergência, procure profissional habilitado ou serviços de emergência.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre sua propriedade, animais, clientes ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:59200> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Tarefas do rebanho e do plantel planejadas** = `28.0`
- **Já feito** = `7.0`
- **Feito por semana** = `1.0`
- **Semanas do plano** = `10.0`

Saídas:

- **Falta fazer**: `21.0`
- **Necessário por semana**: `2.1`
- **Projeção no prazo**: `17.0`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara5920 demo
Farm Animals Planner
{"agent": "ara5920", "name": "Farm Animals Planner", "inputs": [28.0, 7.0, 1.0, 10.0], "result": [21.0, 2.1, 17.0, 25.0]}
$ ./bin/ara5920 calculate 28.0 7.0 1.0 10.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara5920","port":59200}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Sua propriedade, culturas, animais e notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho e não substitui agrônomo, veterinário ou serviços de emergência, não dá recomendação agronômica ou veterinária personalizada e não promete produtividade nem preço. Manejo animal, pragas, saúde e emergência são só educativos. Cuidado animal é rotina tornada visível: água limpa, sombra, pastagem rotacionada, registro de nascimentos e pesos, e veterinário — não aplicativo — para diagnóstico, tratamento e decisões de vacinação.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (59xx · Campo, Agricultura & Vida Rural).
