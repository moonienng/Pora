# Requisitos

## Visão
Um diário por voz para quem tem muitos pensamentos e não consegue manter registros escritos. A pessoa fala livremente, e o app transcreve, resume e organiza, para consulta e acompanhamento ao longo do tempo.

## Requisitos funcionais (MVP)

### Gravação e transcrição
- **RF01** O app deve permitir gravar um áudio.
- **RF02** O app deve permitir enviar um arquivo de áudio já existente.
- **RF03** O app deve transcrever o áudio.

### Resumo
- **RF04** O app deve gerar um resumo geral estruturado.
- **RF05** O app deve extrair tarefas (com data, se citada), sintomas, ideias, pensamentos, sentimentos e problemas.
- **RF06** O app deve montar uma linha do tempo quando o relato descrever uma.
- **RF07** Cada item extraído deve levar ao trecho correspondente do áudio.

### Registros e organização
- **RF08** Cada registro deve reunir áudio, transcrição e resumo em um único pacote.
- **RF09** O usuário deve poder editar a transcrição e o resumo.
- **RF10** O app deve guardar cada registro em uma pasta pelo assunto principal, criando a pasta se necessário.
- **RF11** O usuário deve poder mover registros e criar, renomear e excluir pastas.

### Dashboard
- **RF12** Mostrar os sintomas citados ao longo do tempo.
- **RF13** Mostrar o humor ao longo do tempo.
- **RF14** Listar os problemas em aberto e permitir marcá-los como resolvidos.
- **RF15** Listar as tarefas citadas, com data quando houver, e permitir marcá-las como concluídas.
- **RF16** O usuário deve poder corrigir ou apagar qualquer item do dashboard.

## Requisitos não funcionais
- **RNF01 Privacidade:** a transcrição deve ser feita no próprio aparelho.
- **RNF02 Custo:** usar apenas ferramentas e APIs gratuitas.
- **RNF03 Plataforma:** funcionar em Android.
- **RNF04 Desempenho:** o app não deve pesar no celular.
- **RNF05 Usabilidade:** começar uma gravação deve levar no máximo dois toques.
- **RNF06 Fidelidade:** o resumo deve organizar o que foi dito, sem inventar nem diagnosticar.
- **RNF07 Segurança:** a chave da API não pode ir para o repositório.

## Depois do MVP
- Presilha com acionamento por botão ou comando.
- Sub-resumos por assunto, guardados em pastas diferentes.
- Relatório mensal para levar a consultas médicas.

## Em aberto
- Enviar texto real para uma API gratuita é aceitável? Os termos permitem uso do conteúdo para melhorar o serviço?
- A chave da API ficará onde quando o app for para o celular?
- Um agente só, uma sequência de etapas ou vários agentes?
