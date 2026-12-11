# JobMatch ATS - Gerador de Curriculos ATS Friendly

## Resumo do Projeto

JobMatch ATS e uma aplicacao web que compara um curriculo com uma descricao de vaga e devolve uma versao otimizada (ATS friendly) do curriculo. Resolve o problema de curriculos qualificados serem barrados por sistemas ATS antes de chegar ao RH.

## O Problema que Resolve

Muitos candidatos qualificados nao passam na triagem inicial porque:
- Seus curriculos nao tem as palavras-chave que o ATS procura
- Formatacao inadequada impede a leitura correta pelo sistema
- Falta de correspondencia entre termos da vaga e do curriculo

JobMatch ATS analisa a vaga e o curriculo, identifica gaps e gera uma versao otimizada.

## Funcionalidades Principais

1. Analise de Vaga - Extrai palavras-chave, habilidades e requisitos da descricao
2. Analise de Curriculo - Identifica o que ja esta presente e o que falta
3. Score de Match - Percentual de compatibilidade entre vaga e curriculo
4. Palavras-chave Encontradas/Faltantes - Lista clara do que esta OK e do que adicionar
5. Geracao de Versao ATS Friendly - Curriculo otimizado pronto para exportar
6. Exportacao - Download em PDF e Markdown
7. Regra de Ouro - Nunca inventa experiencia que a pessoa nao tem

## Mega Prompt Usado

```
JobMatch ATS - Gerador de Curriculos ATS Friendly

Contexto:
Criar uma aplicacao web que ajuda candidatos a otimizar seus curriculos para sistemas ATS.
A aplicacao recebe uma descricao de vaga e um curriculo, analisa a compatibilidade e gera uma versao otimizada.

Tech Stack:
- Framework: React + TypeScript (via Lovable)
- UI: shadcn/ui + Tailwind CSS
- Cores: Azul escuro (#1e3a5f) + Verde (#2e7d32) + Cinza claro (#f5f5f5)
- Icones: Lucide React

Telas Necessarias:
1. Landing Page - Hero com proposta de valor, CTA para Comecar Gratis
2. Analise - Duas areas de texto (Vaga + Curriculo), botao Analisar
3. Resultados - Score de match, palavras-chave encontradas/faltantes, curriculo otimizado
4. Exportar - Botoes para PDF e Markdown

Fluxo da Analise:
1. Usuario cola descricao da vaga
2. Usuario cola seu curriculo
3. Sistema extrai keywords da vaga (skills, tecnologias, certificacoes, soft skills)
4. Sistema verifica presenca de cada keyword no curriculo
5. Calcula score de match (ponderado: skills tecnicas 50%, soft skills 20%, certificacoes 15%, experiencia 15%)
6. Gera versao otimizada inserindo keywords faltantes de forma natural
7. Exibe resultado com destaque visual (verde=encontrado, vermelho=faltante, amarelo=parcial)

Regras de Negocio:
- NUNCA inventar experiencia, formacao ou habilidades que o candidato nao tenha
- Inserir keywords apenas onde fazem sentido contextual
- Manter formatacao profissional
- Explicar claramente o que foi alterado e por que

Design System:
- shadcn/ui components (Button, Card, Textarea, Progress, Badge, Tabs, Dialog)
- Espacamento generoso, tipografia legivel
- Modo escuro/claro
- Responsivo mobile-first
```

## Variacoes Testadas no Prompt

- v1: Prompt basico sem design system - resultado generico
- v2: Adicionado shadcn/ui e paleta de cores - visual profissional
- v3: Adicionado fluxo detalhado de analise e regras de negocio - resultado preciso
- v4 (final): Adicionado modo Plan/Build, exportacao PDF, regra nao inventa experiencia

## Ajustes Feitos Apos Primeira Geracao

- Adicionar score ponderado: Score simples nao refletia importancia real das skills
- Separar keywords tecnicas/soft/certs: Analise mais granular para o usuario
- Adicionar exportacao PDF: Requisito real de envio para vagas
- Implementar regra nao inventa: Etica e evitar problemas legais
- Melhorar UX mobile: Maioria usa celular para candidaturas
- Adicionar modo escuro: Preferencia de desenvolvedores
- Validacao de entrada: Evitar analises com textos muito curtos

## Como a Analise Funciona

```
Entrada: Vaga (texto) + Curriculo (texto)
    |
Extracao de Keywords (NLP simples + regex patterns)
    |
Matching: Para cada keyword da vaga -> existe no curriculo?
    |
Score = Soma(peso_i x match_i) / Soma(peso_i)
    |
Geracao: Inserir keywords faltantes em secoes apropriadas
    |
Saida: Score + Lista encontradas/faltantes + Curriculo otimizado
```

## Aplicacao Publicada

https://jobmatch-ats.lovable.app

## Desenvolvedor

Edgar JP
- GitHub: @edgarjp3085
- LinkedIn: Edgar JP

## Licenca

Este projeto e parte do challenge Riachuelo - Criando Produtos com IA da DIO.

---

Construido com Vibe Coding: clareza no prompt, iteracao constante e foco no problema real do usuario.
