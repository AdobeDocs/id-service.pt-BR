---
description: Lançamentos, atualizações ou alterações de recursos do Serviço de ID do visitante para 2017.
keywords: Serviço de ID de visitante
title: Notas de versão de 2017
exl-id: 0b51d3b1-e405-4473-9e1a-f89a55250e5e
TQID: https://experienceleague.adobe.com/lt0zISb6FrqIuziYTt8pA6VZyU4XQkVsIha19v-LU7w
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
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
source-git-commit: 09ee359440c122702a6ce83708c98af3862c9cc9
workflow-type: tm+mt
source-wordcount: 751
ht-degree: 47%

---

# Notas de versão de 2017 {#release-notes}

Lançamentos, atualizações ou alterações de recursos do Serviço de ID do visitante para 2017.

Essas alterações também são capturadas nas [notas de versão do CX Enterprise](https://experienceleague.adobe.com/docs/release-notes/experience-cloud/current.html?lang=pt-BR).

>[!NOTE]
>
>Não existem notas de versão do cliente ou alterações no código para março, abril, maio e outubro de 2017. Para esses meses, o código do Serviço de ID de visitante permaneceu inalterado na v2.1.

## Versão 2.5 {#section-27b441509124493f80984ed09bd9e88b}

Setembro de 2017

<!--
<p>
<note type="important">
Visitor ID Service support for Internet Explorer 6, 7, and 8 is deprecated and will be discontinued in a future release.
</note> </p>
-->

<table id="table_FD24C06C7B3547C3A7673C46B1852A35"> 
 <thead> 
  <tr> 
   <th colname="col1" class="entry"> Recurso </th> 
   <th colname="col2" class="entry"> Descrição </th> 
  </tr> 
 </thead>
 <tbody> 
  <tr> 
   <td colname="col1"> <p> <span class="codeph"> getVisitorValues</span> </p> </td> 
   <td colname="col2"> <p>Esta é uma API assíncrona que retorna os identificadores para o Analytics, o Serviço de ID do visitante, o cancelamento da coleta de dados, a localização geográfica e o conteúdo "blob" de metadados por padrão. Além disso, você pode controlar quais IDs deseja retornar com a enumeração opcional <span class="codeph">visitor.FIELDS</span>. Consulte <a href="../library/get-set/getvisitorvalues.md#reference-b8c9e17c170c4291829a792df46ce279" format="dita" scope="local"> getVisitorValues</a>. </p> </td> 
  </tr> 
 </tbody> 
</table>

**Correções de erros e outras alterações**

* Correção de um bug relacionado ao Chrome que fazia com que o Serviço de ID do visitante exibisse um erro ao clicar no botão Voltar nesse navegador.
* O Serviço de ID do visitante agora rearquiva sincronizações de ID quando a ID da região na resposta da chamada do evento muda.
* Adição de nova documentação, [Políticas de segurança de conteúdo e Serviço de ID do visitante](/help/reference/csp.md#concept-968c423a7392479db0a0d821ae9783e3), que explica como adicionar chamadas para domínios da Adobe usados pelo Serviço de ID do visitante à lista de permissões.

<!--
## Version 2.4 {#section-f4d1608dd8894f558a92b82e83321200}

August, 2017

<table id="table_D9623D34F4444B038F7835750932C8AA"> 
 <thead> 
  <tr> 
   <th colname="col1" class="entry"> Feature </th> 
   <th colname="col2" class="entry"> Description </th> 
  </tr> 
 </thead>
 <tbody> 
  <tr> 
   <td colname="col1"> <p> <span class="codeph"> isCoopSafe</span> </p> </td> 
   <td colname="col2"> <p>An optional, Boolean configuration that determines if the Visitor ID Service sends (or does not send) data to the Adobe Device Co-op. See <a href="../library/function-vars/coopsafe.md#reference-7fbed36f38a048d1a5883c53d430ddf4" format="dita" scope="local"> isCoopSafe</a>. </p> </td> 
  </tr> 
 </tbody> 
</table>

**Revised Documentation**

Updated and revised the [FAQs](/help/faq-intro/faq-intro.md) to include separate FAQs for different CX Enterprise solutions. 
-->

## Versão 2.3 {#section-ae7b1cb1e52e4ca5a46b453a3ba1f571}

Julho de 2017

<table id="table_1448040D09B94A74883A694FCF91EB33"> 
 <thead> 
  <tr> 
   <th colname="col1" class="entry"> Recurso </th> 
   <th colname="col2" class="entry"> Descrição </th> 
  </tr> 
 </thead>
 <tbody> 
  <tr> 
   <td colname="col1"> <p> <span class="codeph"> sdidParamExpiry</span> </p> </td> 
   <td colname="col2"> <p>Quando adicionada à função <span class="codeph">Visitor.getInstance</span>, essa configuração permite substituir o intervalo de expiração padrão da ID de dados complementares (SDID) ao passar essa ID de uma página para a outra. Você usaria a <span class="codeph">sdidParamExpiry</span> com a função auxiliar <span class="codeph">appendSupplimentalDataTo</span>. Consulte <a href="../library/function-vars/sdidparamexpiry.md#reference-cef3fd03c43b4772b2422e220b40a458" format="dita" scope="local">sdidParamExpiry</a>. </p> </td> 
  </tr> 
  <tr> 
   <td colname="col1"> <p> <span class="codeph"> resetState</span> </p> </td> 
   <td colname="col2"> <p>Essa função foi projetada principalmente para clientes do A4T e tem como objetivo ajudar a solucionar problemas que podem surgir ao trabalhar com IDs em sites/telas ou aplicativos de uma única página. Consulte <a href="../library/get-set/resetstate.md#reference-47fc00ae139042d795d78244d9970139" format="dita" scope="local">resetState</a>. </p> </td> 
  </tr> 
 </tbody> 
</table>

**Correções de erros e outras alterações**

* Correção de um bug no `VisitorAPI.js` v2.2 que impedia que o Serviço de ID do visitante e o Target trabalhassem juntos no Internet Explorer.
* Código revisado para ajudar a melhorar como o Serviço de ID do visitante envia dados para o Destination Publishing iFrame. Isso ajuda a reduzir o uso da CPU.

## Versão 2.2 {#section-b7dee2495c29470e9b3a3132ec1fd951}

Data de lançamento: de junho de 2017

<table id="table_7E412383E89D46759B00FE7328C9946F"> 
 <thead> 
  <tr> 
   <th colname="col1" class="entry"> Recurso </th> 
   <th colname="col2" class="entry"> Descrição </th> 
  </tr> 
 </thead>
 <tbody> 
  <tr> 
   <td colname="col1"> <p> <a href="../library/function-vars/whitelistdomain.md#reference-999899ff7b5b429a8824c9db7a379808" format="dita" scope="local"> whitelistParentDomain e whitelistIframeDomains </a> </p> </td> 
   <td colname="col2"> <p>Essas configurações permitem que diferentes instâncias do código do Serviço de ID de visitante implementado em um iFrame e na página pai se comuniquem entre si. Foram projetadas para ajudar a resolver problemas com casos de uso específicos onde pode-se ou não controlar a página ou o domínio principal e onde há código do Serviço de ID do visitante sendo carregado no iFrame de um domínio sob seu controle. </p> </td> 
  </tr> 
 </tbody> 
</table>

## Atualizações da documentação de maio {#section-1d36b91bb7a140ce8a145251ffac9f2f}

<table id="table_CD031A716A694E8FA89695C9B614BC91"> 
 <thead> 
  <tr> 
   <th colname="col1" class="entry"> Tópico </th> 
   <th colname="col2" class="entry"> Descrição </th> 
  </tr> 
 </thead>
 <tbody> 
  <tr> 
   <td colname="col1"> <p> <a href="../faq-intro/faq.md" format="dita" scope="local"> Perguntas frequentes </a> </p> </td> 
   <td colname="col2"> <p>Atualização da seção <span class="keyword">Analytics</span> com informações sobre como encontrar informações do servidor de rastreamento. </p> </td> 
  </tr> 
 </tbody> 
</table>

## Atualizações da documentação de abril {#section-df3e5a85448c4001a6791517520ae06e}

<table id="table_ADC2636240654C69B8B6A45849024540"> 
 <thead> 
  <tr> 
   <th colname="col1" class="entry"> Tópico </th> 
   <th colname="col2" class="entry"> Descrição </th> 
  </tr> 
 </thead>
 <tbody> 
  <tr> 
   <td colname="col1"> <p> <a href="../library/function-vars/subdomain-config.md#reference-8ad017b3e5d24d34b3da25e8f8a56196" format="dita" scope="local"> audienceManagerServer e audienceManagerServerSecure </a> </p> </td> 
   <td colname="col2"> <p>Adicionados links para a documentação do <span class="keyword">Audience Manager</span> descrevendo as chamadas para o domínio <span class="codeph">demdex.net</span>. </p> </td> 
  </tr> 
  <tr> 
   <td colname="col1"> <p> <a href="../library/function-vars/subdomain-config.md" format="dita" scope="local"> Como entender a sincronização de ID e taxas de correspondência </a> </p> </td> 
   <td colname="col2"> <p>Seção <span class="keyword">Media Optimizer</span> revisada para descrever a chamada para <span class="codeph">cm.eversttech.net</span>. Esta é a sincronização de ID automática que o Serviço de ID do visitante executa com o <span class="keyword"> Media Otimizer</span>. Esse recurso foi lançado em janeiro de 2017. Consulte a <a href="../release-notes/notes-2017.md#section-0ceac6007c1241b58ad607e2b76b2b7e" format="dita" scope="local">Versão 2.0</a> abaixo. </p> </td> 
  </tr> 
 </tbody> 
</table>

## Versão 2.1 {#section-5e666dc47c2f4f92999e92697d75799e}

Data de lançamento: de fevereiro de 2017

**Recursos**

<table id="table_1F7E1CF091604D22B1D9F3F1AE4DB2D7"> 
 <thead> 
  <tr> 
   <th colname="col1" class="entry"> Recurso </th> 
   <th colname="col2" class="entry"> Descrição </th> 
  </tr> 
 </thead>
 <tbody> 
  <tr> 
   <td colname="col1"> <p> Propriedade da API do Serviço de ID de Visitante, <span class="codeph"> idSyncContainerID</span></p> </td> 
   <td colname="col2"> <p>Essa propriedade configura a ID de contêiner usada pelo <span class="keyword">Audience Manager</span> para sincronizações de ID. Consulte <a href="/help/library/function-vars/idsyncontainerid.md" format="https" scope="external"> idSyncContainerID</a>. </p> </td> 
  </tr> 
  <tr> 
   <td colname="col1"> <p>Método API do Serviço de ID de Visitante, <span class="codeph">appendSupplementalDataIDTo(<span class="varname"> URL</span>,<span class="varname"> SDID</span>)</span></p> </td> 
   <td colname="col2"> <p>Este método público anexa a <span class="wintitle">ID de Dados Suplementares</span> (SDID) como um parâmetro de string de consulta a um URL de redirecionamento. Consulte <a href="../library/get-set/appendsupplementaldataidto.md#reference-65d09de6fde0418f8c62fa79304a755d" format="dita" scope="local"> appendSupplementalDataIDTo</a>. (MCID-285) </p> </td> 
  </tr> 
 </tbody> 
</table>

**Correções**

Correção de um bug que fazia com que o Serviço de ID do visitante fizesse chamadas redundantes de servidor para uma ID em vez de usar a ID armazenada no cookie AMCV. (MCID-296)

**Nova documentação**

[Usando a pré-busca DNS com diferentes Soluções e Serviços Corporativos da CX](https://experienceleague.adobe.com/docs/core-services/interface/more-resources/dns-prefetch.html?lang=pt-BR)

## Versão 2.0 {#section-0ceac6007c1241b58ad607e2b76b2b7e}

Janeiro de 2017

>[!IMPORTANT]
>
>O código Serviço de ID de visitante v2.0 sincroniza IDs automaticamente com o Adobe Media Otimizer por padrão. Isso significa que você visualizará uma chamada da página para `cm.eversttech.net`, que é um domínio herdado do Media Otimizer controlado pela Adobe. Consulte também [Como entender a sincronização de IDs e as taxas de correspondência](../introduction/match-rates.md#concept-e55cf228b90c457fbee8c3cb06b195ab).

**Correções e melhorias**

* Correção de um erro que impedia o AppMeasurement de fazer chamadas de rastreamento para o Analytics. (MCID-254, MCID-256, MCID-286)
* Correção de um bug que prevenia a falha imediata do Serviço de ID do visitante caso o bloqueador de anúncios do visitante estivesse ativado e configurado para excluir o domínio demdex.net. Esse erro é raro e incomum, pois a maioria das ferramentas de bloqueio de anúncios não bloqueia o domínio demdex.net. (MCID-233)
* Correção de um bug causado pelas interações entre o código do Serviço de ID do visitante e um script personalizado no site de um cliente. Esse problema impedia que o Internet Explorer 9 carregasse páginas da Web. (MCID-206)

## Anos anteriores {#section-aaabe2b7b0f04641b24acffc11cd7d2e}

Notas de versão anteriores do Serviço de ID de visitante.

