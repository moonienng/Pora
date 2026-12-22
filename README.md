# Porá

Diário por voz para quem tem muitos pensamentos e não consegue manter registros escritos. Você fala livremente, e o app transcreve, resume e organiza.

> **Status:** em fase de planejamento. As funcionalidades abaixo ainda não foram implementadas.

## O que o app vai fazer
- Gravar ou receber um áudio e transcrevê-lo no próprio aparelho
- Gerar um resumo com tarefas, sintomas, ideias, sentimentos e linha do tempo
- Ligar cada item ao trecho correspondente do áudio
- Organizar os registros em pastas automaticamente
- Mostrar um dashboard com tarefas, sintomas, humor e problemas em aberto

## Roadmap
- [ ] Resumo: transcrição → JSON e Markdown
- [ ] Transcrição local de áudio
- [ ] App Android: gravar, salvar e editar
- [ ] Pastas automáticas
- [ ] Dashboard

Depois do MVP: presilha gravadora, sub-resumos por assunto e relatório mensal.

## Tecnologias
- API gratuita do Gemini (Google AI Studio) para o resumo
- Demais escolhas a definir na etapa de arquitetura

## Privacidade
A transcrição será feita localmente. O texto transcrito será enviado a uma API externa para gerar o resumo.

## Documentação
- [Requisitos](docs/requisitos.md)
