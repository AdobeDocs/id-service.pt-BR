---
description: Métodos de implementação padrão vs. não padrão do Serviço de ID do visitante.
keywords: Serviço de ID de visitante
title: Métodos de implementação
exl-id: 0fe40a3c-bdcd-4290-bcd7-25344ff108d6
TQID: https://experienceleague.adobe.com/VcMKVPqOHJHqwX4CTYHeeQnqrEzwLLJ9xn2-e1vDr-k
product_v2:
  - id: e1971122-7081-4556-9222-8a31bd71800c
    internal-label: Experience Cloud Services
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
source-git-commit: 09ee359440c122702a6ce83708c98af3862c9cc9
workflow-type: tm+mt
source-wordcount: 151
ht-degree: 33%

---

# Métodos de implementação

Você pode escolher um método padrão de implementação do Serviço de ID de visitante usando tags ou um método não padrão.

>[!IMPORTANT]
>
>Leia e entenda os [requisitos do Serviço de ID de Visitante](../reference/requirements.md) antes de começar a usar esses procedimentos.

## Implementação padrão {#section-ea1e5270f2184f85a2e85214a6ac60cb}

A Adobe recomenda o uso de [tags](https://experienceleague.adobe.com/docs/experience-platform/tags/home.html?lang=pt-BR) para implementar o Serviço de ID de Visitante. Esse método garante a integração com outras soluções CX Enterprise, simplifica os fluxos de trabalho de implementação e garante automaticamente a inserção e o sequenciamento corretos do código.

## Implementações não padrão {#section-2c4f2db1f9704315a7cccab6d2e07113}

Os procedimentos e exemplos de código neste guia podem ajudar você a configurar o Serviço de ID de visitante de forma manual e não padrão. Observe que essas implementações são muitas vezes complexas e desafiadoras do ponto de vista técnico. Elas podem exigir recursos de engenharia que são insuficientes da sua parte ou consumir o tempo de suporte contratado do seu consultor da Adobe.

