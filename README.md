# IA Entrevistador

Simulador de entrevistas técnicas com inteligência artificial que combina *prompt engineering* e rubricas de avaliação para conduzir processos seletivos realistas, gerar perguntas sob medida e entregar feedback prático e direcionado.

## Objetivo

Ajudar candidatos a treinar para entrevistas técnicas e comportamentais com foco em lacunas reais de conhecimento — saindo de respostas genéricas para avaliações estruturadas com critérios objetivos, perguntas de aprofundamento (*follow-ups*) e plano de revisão.

## Estrutura do Repositório

```text
ia-entrevistador/
├── README.md
├── index.html
├── prompts/
│   ├── entrevistador.txt
│   └── avaliador.txt
└── schemas/
    └── rubrica.json
```

## Funcionalidades

- **Calibração por contexto:** adapta dificuldade, foco e vocabulário conforme vaga, senioridade, stack e tipo de rodada.
- **Entrevista adaptativa:** dispara *follow-ups* quando a resposta é superficial ou omite trade-offs importantes.
- **Avaliação por rubrica:** pontua dimensões separadas (precisão técnica, profundidade, comunicação e trade-offs).
- **Relatório pós-entrevista:** consolida pontos fortes, riscos de reprovação e exercícios curtos de revisão.

## Arquitetura do Fluxo

1. **Setup da Sessão:** usuário informa vaga, nível (`Júnior`, `Pleno`, `Sênior`), stack e número de perguntas.
2. **Orquestração de Prompts:**
   - `prompts/entrevistador.txt`: conduz a conversa uma pergunta por vez sem entregar a resposta antes da hora.
   - `prompts/avaliador.txt`: analisa a resposta do candidato contra a rubrica JSON (`schemas/rubrica.json`) e decide se faz *follow-up* ou avança.
3. **Relatório Final:** consolida as notas por critério, aponta gaps e gera um plano de ação objetivo.

## Exemplo de Entrada

```json
{
  "vaga": "Desenvolvedor Backend",
  "nivel": "Pleno",
  "stack": [".NET 8", "C#", "SQL Server"],
  "tipo_rodada": "Técnica",
  "quantidade_perguntas": 5
}
```

## Como Testar Localmente

1. Abra o arquivo `index.html` diretamente no navegador para testar o fluxo interativo simulado.
2. Para conectar a uma LLM real, substitua a lógica de `mockRubrica` no `<script>` por uma chamada `fetch()` para seu backend ou API usando os prompts da pasta `prompts/`.

## Roadmap

- [x] Definição de prompts base e rubrica de avaliação
- [x] Protótipo web inicial (`index.html`)
- [ ] Integração com API de LLM (OpenAI / Gemini / Ollama)
- [ ] Exportação de relatório pós-entrevista (Markdown / PDF)
- [ ] Histórico de sessões e evolução de pontuação por tema
