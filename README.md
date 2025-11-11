# Estudo de Caso: Agente de Moderação de Comentários para Instagram (Make.com)

Este projeto é um estudo de caso de um agente de IA para gestão de comunidade, construído na plataforma Make.com. A solução foi desenhada para monitorar, classificar e responder automaticamente a comentários em posts do Instagram, sendo **implementada com sucesso em contas de duas entidades do setor público (Prefeituras)**.

---

## 🎯 O Problema de Negócio

Contas de Instagram de grande visibilidade, especialmente no setor público, enfrentam um volume massivo de comentários que misturam:

* **Ruído Alto:** Spam, emojis, marcações de usuários, e comentários genéricos ("top", "show").
* **Sinal Valioso:** Dúvidas reais de cidadãos, reclamações, sugestões e elogios que exigem uma resposta.

A moderação manual é cara, lenta (não 24/7) e sobrecarrega a equipe de comunicação, que gasta mais tempo filtrando ruído do que engajando com o público.

## solution 🛠️ A Arquitetura da Solução

Para resolver isso, criei uma arquitetura de "Triagem e Resposta" com duas IAs, garantindo eficiência e relevância:

1.  **Gatilho (Webhook):** A automação é iniciada instantaneamente a cada novo comentário.
2.  **Filtro de Segurança:** A automação verifica se o comentário não é da própria página, para evitar loops.
3.  **Delay de Humanização (Sleep):** O fluxo aguarda 20 segundos para que a resposta não pareça instantaneamente robótica.
4.  **IA #1: O "Classificador" (OpenAI):** O comentário é enviado a um primeiro assistente de IA com uma única tarefa: classificar se o comentário é "Ruído" (ignorar) ou "Sinal" (responder). Ele ignora spams, emojis e marcações.
5.  **Busca de Contexto (Get Media):** **Apenas se** o comentário for classificado como "Sinal", a automação busca a legenda (caption) do post original onde o comentário foi feito.
6.  **IA #2: O "Respondente" (OpenAI):** Um segundo assistente de IA, mais avançado, é ativado. Ele recebe o **comentário do usuário + a legenda do post** para gerar uma resposta *contextualmente relevante*.
7.  **Ação (Responder Comentário):** A resposta gerada é publicada como uma réplica direta ao comentário do usuário.
8.  **Tratamento de Erro:** O módulo final ignora erros (ex: se o usuário apagar o comentário antes da resposta), garantindo que a automação nunca pare.

## 🖼️ Visualização do Fluxo

Abaixo está o screenshot do cenário no Make.com. (Informações confidenciais, como nomes de clientes e IDs de assistentes, foram omitidas).

<img width="981" height="707" alt="image" src="https://github.com/user-attachments/assets/6c8b54cc-bba6-4e8b-ac7d-6dcc1dbf3f52" />


## 🔑 Destaques Técnicos

* **Plataforma:** Make.com (Integromat)
* **Arquitetura:** "Two-Step AI" (Triagem e Resposta Contextual).
* **IA & LLMs:** OpenAI (Assistants API).
* **Integração:** Instagram Business API.
* **Boas Práticas:** Filtro anti-loop, delay de humanização e tratamento de erros.

## 📈 Resultado (Impacto no Negócio)

* **Engajamento 24/7:** Garante que cidadãos com dúvidas ou elogios sejam respondidos a qualquer hora do dia.
* **Filtragem de Spam:** Reduziu drasticamente o "ruído" nos comentários, limpando a seção para interações mais valiosas.
* **Eficiência da Equipe:** Liberou a equipe de comunicação para focar em casos complexos (reclamações que precisam de escalonamento) em vez de responder perguntas repetitivas ou filtrar spam.
* **Prova de Conceito:** A solução foi validada e implementada com sucesso em duas contas governamentais.
