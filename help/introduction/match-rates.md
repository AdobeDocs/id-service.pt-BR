---
description: Uma visão geral dos processos de sincronização de ID e taxas de correspondência no Serviço de ID do visitante, incluindo o Adobe Media Otimizer e o Serviço de ID do visitante.
keywords: Serviço de ID de visitante
title: Como entender a sincronização de ID e taxas de correspondência
exl-id: 9386824c-7d04-459b-9417-45b67f8a7b37
TQID: https://experienceleague.adobe.com/BNwk0vuY8bpEtqlaQjqkw22hZ-piNnnrHYjuy7Vam-Q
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
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 09ee359440c122702a6ce83708c98af3862c9cc9
workflow-type: tm+mt
source-wordcount: 860
ht-degree: 46%

---

# Como entender a sincronização de ID e taxas de correspondência{#understanding-id-synchronization-and-match-rates}

Uma visão geral dos processos de sincronização de ID e taxas de correspondência no Serviço de ID do visitante, incluindo o Adobe Media Otimizer e o Serviço de ID do visitante.

## Sincronização de ID e taxas de correspondência {#section-f652aae7234945e89d26dd833c5215fb}

A sincronização de ID corresponde IDs atribuídas pelo Serviço de ID do visitante às IDs atribuídas aos visitantes do site pelos clientes. Por exemplo, considere que o Serviço de ID de visitante atribuiu uma ID de visitante 1234. Outra plataforma conhece esse visitante pela ID 4321. O Serviço de ID do visitante mapeia essas IDs em conjunto durante o processo de sincronização. Os resultados adicionam novos pontos de dados ao que nossos clientes sabem sobre os visitantes do site. E, se o Serviço de ID do visitante não corresponder a uma ID, ele criará uma nova ID e a usará para sincronização futura.

As taxas de correspondência avaliam e validam a eficácia do processo de sincronização de ID. As altas taxas de correspondência sugerem que um serviço específico será mais eficiente e fornecerá acesso a um público-alvo online maior do que um serviço com taxas de correspondência baixas. A comparação das taxas de correspondência é uma maneira quantificável de avaliar diferentes plataformas de anúncio integradas.

![](assets/idsync2.png)

**Garantia de altas taxas de correspondência**

Uma implementação adequada ajuda a garantir altas taxas de correspondência, pois permite que o Serviço de ID do visitante defina os cookies necessários para funcionar e sincronizar IDs com parceiros de dados habilitados. No entanto, fatores como conexões lentas com a Internet, coleta de dados de dispositivos móveis ou redes sem fio podem afetar o modo como o Serviço de ID do visitante coleta, sincroniza e corresponde IDs. Essas variáveis do lado do cliente estão além do controle do Serviço de ID do visitante ou da Adobe.

## Descrição do processo de sincronização de ID {#section-a541a85cbbc74f5682824b1a2ee2a657}

O Serviço de ID de visitante sincroniza IDs em tempo real. Esse processo funciona no navegador em vez de fazer uma transferência de dados de servidor para servidor. A tabela a seguir descreve as etapas no processo de sincronização de ID.

**Etapa 1: carregar a página**

Quando um visitante entra no site e carrega uma página, a função `Visitor.getInstance` faz uma chamada [CORS](../reference/cors.md#concept-6c280446990d46d88ba9da15d2dcc758) ou JSON-P para o Serviço de ID do Visitante. O Serviço de ID de visitante responde com um cookie que inclui a ECID do visitante. A MID é um identificador exclusivo atribuído a cada visitante do site. Consulte também [Cookies e o Serviço de ID de visitante](../introduction/cookies.md).

**Etapa 2: carregar iFrame**

Enquanto o corpo da página é carregado, o Serviço de ID do visitante carrega um iFrame chamado de *`Destination Publishing iFrame`*. O [!UICONTROL Destination Publishing iFrame] carrega um domínio separado da página principal. Esse design ajuda a garantir o desempenho da página e melhora a segurança, pois o iFrame:

* Carrega de forma assíncrona em relação à página principal. Ou seja, a página principal pode ser carregada de modo independente do [!UICONTROL Destination Publishing iFrame]. O carregamento do iFrame e dos pixels de sincronização de ID no iFrame não afeta a página principal nem a experiência do usuário.
* Carrega o mais rápido possível. Se for muito rápido, é possível carregar o iFrame após o evento de carregamento da janela (não recomendado). Consulte [idSyncAttachIframeOnWindowLoad](../library/function-vars/idsyncattachiframeonwindowload.md#reference-b86b7112e0814a4c82c4e24c158508f4) para obter mais informações.
* Impede que o código no iFrame tenha acesso à página principal ou a afete.

Consulte também [Como o Serviço de ID de visitante solicita e define IDs...](../introduction/id-request.md#concept-2caacebb1d244402816760e9b8bcef6a).

**Etapa 3: Acionar sincronizações de ID**

A sincronização de ID é um URL acionado no Destination Publishing iFrame. Como mostrado no exemplo genérico, um URL de sincronização de ID contém o ponto de extremidade de sincronização de ID do parceiro e um URL de redirecionamento, ou seja, um redirecionamento para a Adobe que inclui a ID.

`http://abc.com?partner_id=abc&sync_id=123&redir=http://dpm.demdex.net/ibs:dpid=<ADOBE_PARTNER_ID>&dpuuid=<PARTNER_UUID>`

Consulte também, [Sincronização de ID para transferências de dados de entrada](https://experienceleague.adobe.com/docs/audience-manager/user-guide/implementation-integration-guides/sending-audience-data/batch-data-transfer-process/id-sync-http.html?lang=pt-BR).

**Etapa 4: armazenamento de IDs**

As IDs sincronizadas são armazenadas na [borda e nos servidores de dados principais](https://experienceleague.adobe.com/docs/audience-manager/user-guide/reference/system-components/components-edge.html?lang=pt-BR).

## Serviços de sincronização gerenciam a sincronização da ID {#section-cd5784d7ad404a24aa28ad4816a0119a}

O termo *`Sync Services`* se refere às tecnologias internas da CX Enterprise responsáveis pela sincronização de ID. Esse serviço está habilitado por padrão. Para desabilitá-la, adicione uma [variável opcional](../library/function-vars/disableidsync.md#reference-589d6b489ac64eddb5a7ff758945e414) à função Serviço de ID de Visitante `Visitor.getInstance`. Os Serviços de sincronização corresponde diferentes ECIDs, como:

* IDs de cookies de terceiros da CX Enterprise para ECIDs primárias.

* IDs de cookies primários da CX Enterprise para as IDs do Adobe Media Otimizer (AMO).

* IDs de cookies de terceiros da CX Enterprise para provedores de dados de terceiros e IDs da plataforma de direcionamento. Isso inclui serviços e plataformas, como provedores de dados, plataformas sob demanda e/ou de suprimento, redes de anúncios, trocas etc.
* IDs de cookie primário da CX Enterprise para IDs de parceiros de vários dispositivos.

## Sincronização de ID com a Adobe Advertising Cloud {#section-642c885ea65d45ffb761f78838735016}

A Adobe Advertising Cloud (anteriormente chamada de Adobe Media Otimizer) é uma exceção no processo de sincronização de ID com base no iFrame. Como a Advertising Cloud é um domínio confiável, as sincronizações de ID ocorrem de uma página principal em vez de na [!UICONTROL Destination Publishing iFrame]. Durante a sincronização, o Serviço de ID de visitante chama a Advertising Cloud em `cm.eversttech.net`, que é um nome de domínio herdado usado pela Advertising Cloud antes da aquisição pela Adobe. O envio de dados para a Advertising Cloud ajuda a melhorar as taxas de correspondência e é automático para clientes do Serviço de ID de visitante que usam a versão 2.0 (ou posterior). Consulte também [Cookies da Advertising Cloud](https://experienceleague.adobe.com/docs/core-services/interface/administration/ec-cookies/cookies-advertising-cloud.html?lang=pt-BR).

>[!MORELIKETHIS]
>
>* [Compreender as chamadas ao domínio Demdex](https://experienceleague.adobe.com/docs/audience-manager/user-guide/reference/demdex-calls.html?lang=pt-BR)

