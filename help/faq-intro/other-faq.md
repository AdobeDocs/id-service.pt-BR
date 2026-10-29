---
description: Perguntas frequentes sobre recursos, funcionalidades e problemas relacionados ao uso de outras soluções CX Enterprise com o Serviço de ID de visitante.
keywords: Serviço de ID de visitante
title: Perguntas frequentes de outras soluções da CX Enterprise
exl-id: d1164951-01c9-4375-981a-f87d8a280e4b
TQID: https://experienceleague.adobe.com/fn7ZHenELGcFGr3PI8cQRr0xk4xEIEqB180kDWTe4KM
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
source-git-commit: 09ee359440c122702a6ce83708c98af3862c9cc9
workflow-type: tm+mt
source-wordcount: 164
ht-degree: 7%

---

# Perguntas frequentes de outras soluções da CX Enterprise{#faqs-for-other-experience-cloud-solutions}

Perguntas frequentes sobre recursos, funcionalidades e problemas relacionados ao uso de outras soluções CX Enterprise com o Serviço de ID de visitante.

## Analytics e Audience Manager {#section-b3dd206d497041acb04554c6fb1c912a}

**O histórico de visitas de um usuário poderá ser exportado do Adobe Analytics para o Audience Manager depois que eu implementar o Serviço de ID de visitante?**

Existem duas opções aqui:

* Se um usuário tiver uma atividade de visitação após a implementação do Serviço de ID de visitante, o visitante e seu histórico serão incluídos na exportação de dados para o Audience Manager.
* Se um usuário não tiver uma atividade de visitação após a implementação do Serviço de ID de visitante, o visitante e seu histórico não serão incluídos na exportação de dados para o Audience Manager. Como a nova atividade não está presente, não temos como associar a ID do Analytics à ECID.

