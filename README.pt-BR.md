# Guia de Saúde no Bairro · ARA 6074

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6074/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6074/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Guia de Saúde no Bairro logo">

**Guia de serviços de saúde pública da cidade.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Guia de serviços de saúde pública da cidade. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Catalogue por necessidade, não por alfabeto: urgência, atenção básica, farmácia, saúde mental, odontologia — o guia responde 'onde vou para isso?'
- Serviços mudam horários e portas: date cada registro e reconfirme antes de uma viagem longa pela cidade.
- Progresso é informação, não pressão: uma semana mais lenta é dado para o plano, e a vida real dita o ritmo antes de qualquer prazo.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:60740> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Serviços públicos a catalogar no guia** = `60.0`
- **Já catalogados** = `24.0`
- **Serviços catalogados por semana** = `4.0`
- **Semanas de catalogação** = `6.0`

Saídas:

- **Falta catalogar**: `36.0`
- **Necessário por semana**: `6.0`
- **Projeção de catalogados**: `48.0`
- **Progresso até aqui (%)**: `40.0`

```console
$ ./bin/ara6074 demo
Guia de Saúde no Bairro
{"agent": "ara6074", "name": "Neighborhood Health Guide", "inputs": [60.0, 24.0, 4.0, 6.0], "result": [36.0, 6.0, 48.0, 40.0]}
$ ./bin/ara6074 calculate 60.0 24.0 4.0 6.0 1
```

![Número principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara6074","port":60740}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números. Rota desconhecida responde JSON 404, método errado em rota conhecida JSON 405, entrada inválida JSON 400.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus dados nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Organizador educativo e local: sem contas, sem rastreamento, e nenhum dado de saúde sai deste aparelho. Não substitui profissional de saúde nem serviços de emergência e não dá recomendação médica personalizada. Em emergência, ligue para os serviços de emergência. Serviços mudam horários e portas: date cada registro e reconfirme antes de uma viagem longa pela cidade.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de variante, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (60xx · Bairro, Cidade & Vida Urbana).
