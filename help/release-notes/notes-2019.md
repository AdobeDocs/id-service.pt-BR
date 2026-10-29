---
description: Lançamentos, atualizações ou alterações de recursos do Serviço de ID do visitante.
keywords: Serviço de ID de visitante
title: Notas de versão de 2019
exl-id: 11439e27-9740-4afc-a2b8-5e35d179f34f
TQID: https://experienceleague.adobe.com/KnO04dnP6z7gKrr8vkFiiToDSBfClpiOJkGq8949ahA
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
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 09ee359440c122702a6ce83708c98af3862c9cc9
workflow-type: tm+mt
source-wordcount: 426
ht-degree: 67%

---

# Notas de versão de 2019 {#release-notes}

Lançamentos, atualizações ou alterações de recursos do Serviço de ID do visitante.

## Versão 4.4.1

Adicionar caixa de seleção de aprovação prévia de análise de mídia na extensão de tag [!UICONTROL Experience Cloud ID Service].

**Correções**

* Problema com a análise da cadeia de caracteres de entrada preOptInApprovals da extensão de tag [!UICONTROL Experience Cloud ID Service].
* Queda de desempenho quando o trackingServer está em uso.

## Versão 4.4 {#version-4point4}

**Novo recurso**

[Suporte a hash SHA 256 para setCustomerIDs](/help/reference/hashing-support.md). O Serviço de ID do visitante (ECID) é compatível com o algoritmo de hash SHA -256 que permite transmitir IDs do cliente ou endereços de email e enviar IDs com hash.

**Correções, melhorias, aprimoramentos**

* Fizemos uma atualização de configuração no `cookieDomain`. A biblioteca ECID agora filtra a string vazia `cookieDomain` e `initConfig` e usa o domínio do cookie de nível superior, retornado pelo método getDomain.
* Corrigimos um erro relacionado ao `getVisitorValues` no `localVisitor`.
* Corrigimos um erro em que havia uma inconsistência no valor MCOPTOUT no navegador Safari, retornado pelo método `getVisitorValue`.
* Atualizamos a biblioteca de aceitação adicionando `optIn.off` para cancelar a inscrição nos eventos.
* Corrigimos um erro relacionado à função setTimeout, em que `setTimeout` violava a Política de segurança de conteúdo (CSP) em alguns sites do cliente.

## Versão 4.3 {#version-4point3}

**Suporte para ITP 2.1**. Se um servidor de rastreamento estiver definido em um CNAME próprio, um novo cookie (s_ecid) será colocado com o valor ECID. A biblioteca ECID faz referência ao valor para manter a ID além de 7 dias. Consulte [Métodos de biblioteca da ECID em um mundo da ITP Safari](/help/reference/ecid-library-methods.md).

**Correção de erro para a configuração secureCookie.**

## Versão 4.1

Atualização `publishDestinations` de acordo com alteração da nova API. Com essa atualização, as informações do referenciador da página podem ser expostas durante a sincronização de ID, se desejado.

## Versão 4.2

Suporte para o plug-in do Audience Manager para IAB TCF, disponível por meio do objeto ECID Opt-in.

**Correções**

* Falha do IAB + OptIn em obter o MID para clientes retornantes.
* Correção de um erro na configuração doesOptInApply de opt-in.
* A opção de não participação ECID desabilita sincronizações de ID.

## Versão 4.0 {#section-51a4be943bbe41558f196ef2654513e2}

**Serviço de aceitação**. O Opt-in é uma extensão da ECID que permite controlar se (e quais) as bibliotecas do CX Enterprise podem criar cookies nas páginas da Web dos visitantes. Usando [tags](https://experienceleague.adobe.com/docs/experience-platform/tags/home.html?lang=pt-BR), é possível simplificar a obtenção dos consentimentos de Opt-in dos visitantes da solução CX Enterprise, permitindo que o Analytics, o Target, o Audience Manager e outras ou todas as soluções CX Enterprise sejam aceitos no seu sistema de gerenciamento de consentimento.

## Versão 3.4 {#section-046ce29b43af47cc849d4091098f5927}

| Item | Descrição |
|---|---|
| O sinalizador `disableIdSyncs` não está funcionando ao passar uma string. | Fixo. Os valores definidos no `disableidSyncs` parâmetro para a `getInstance` função agora são honrados. |
| IFrames de terceiros não obtêm a ECID | Correção da ECID no Safari Mobile e ACIDs em vários iFrames que não estavam funcionando. |

