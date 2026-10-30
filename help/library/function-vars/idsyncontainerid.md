---
description: Essa propriedade define a ID do contêiner de origem dos dados que você deseja usar para sincronizações de ID.
keywords: Serviço de ID de visitante
title: idSyncContainerID
exl-id: 6c4cd41b-902b-4872-8c3f-475a834b76f4
TQID: https://experienceleague.adobe.com/bDW5Z4LKbLW2igmRsJ-QxajnBj8KyvoTypUjUekElj4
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
source-wordcount: 328
ht-degree: 57%

---

# idSyncContainerID{#idsynccontainerid}

Essa propriedade define a ID do contêiner de origem dos dados que você deseja usar para sincronizações de ID.

Conteúdo:

<ul class="simplelist"> 
 <li> <a href="../../library/function-vars/idsyncontainerid.md#section-b0c50732b1c84bed8616e82e8e83d58c" format="dita" scope="local"> Sintaxe e amostra de código </a> </li> 
 <li> <a href="../../library/function-vars/idsyncontainerid.md#section-6aed44fbe9d6401a8f912cb0d98339a7" format="dita" scope="local"> O que são contêineres e quando devo usá-los? </a> </li> 
 <li> <a href="../../library/function-vars/idsyncontainerid.md#section-f283cb69c8de4348b5316cc4e02a3e9e" format="dita" scope="local"> Definir IDs de contêineres ao usar DIL e VisitorAPI.js </a> </li> 
</ul>

## Sintaxe e amostra de código {#section-b0c50732b1c84bed8616e82e8e83d58c}

**Sintaxe:** `idSyncContainerID: *`valor da ID do contêiner`*`

**Amostra de código:**

```js
var visitor = Visitor.getInstance ("INSERT-IMS-ORG-ID-HERE",{ 
   ... 
   //Set container ID 
   idSyncContainerID:80 
});
```

## O que são contêineres e quando devo usá-los? {#section-6aed44fbe9d6401a8f912cb0d98339a7}

**Contêineres**

Os contêineres são objetos criados pelo Audience Manager. Embora não sejam acessíveis externamente, esses containers listam todas as fontes de dados que:

* Estão disponíveis para você, mas não são usadas na sincronização de ID.
* Estão sendo usadas para sincronização de ID.

Mesmo se você não for um cliente do Audience Manager, sua conta terá esses contêineres se estiver trocando IDs com diferentes fontes de dados em páginas diferentes do seu domínio. Isso ocorre porque o Audience Manager fornece a tecnologia e a funcionalidade de back-end que permite a sincronização de ID.

**Casos de uso**

Dependendo da situação, pode ser ou não necessário adicionar essa configuração ao código do Serviço de ID de visitante.

<table id="table_48621F343C7F4760A75F6BCC2DB2DA20"> 
 <thead> 
  <tr> 
   <th colname="col1" class="entry"> Condição </th> 
   <th colname="col2" class="entry"> Descrição </th> 
  </tr> 
 </thead>
 <tbody> 
  <tr> 
   <td colname="col1"> <p> <b>Não é necessário</b> </p> </td> 
   <td colname="col2"> <p>Não é necessário usar essa configuração se: </p> <p> 
     <ul id="ul_4D6F794CD65C43D0BEFBA6F5DE420C2E"> 
      <li id="li_0F048A6AC7BE4450AFA1B20B1AC25808">Você usa o Serviço de ID de visitante com qualquer solução CX Enterprise e não executa sincronizações de ID com outras fontes de dados. Nesse caso, sua conta tem um container padrão com ID 0 e nenhuma ação é necessária. </li> 
      <li id="li_5657D64D9406407D9B4DB7D8BE4F8EE4">Todas as suas fontes de dados estão em um único container. </li> 
     </ul> </p> </td> 
  </tr> 
  <tr> 
   <td colname="col1"> <p> <b>Necessário</b> </p> </td> 
   <td colname="col2"> <p>Você precisa usar essa configuração quando todas essas condições são aplicáveis: </p> <p> 
     <ul id="ul_9AFD14FC5A2745F7BD7BE7B64545DA62"> 
      <li id="li_04F0EFBBD71B43608CAAA7E7409D33FE">Você não usa o <span class="keyword">Audience Manager </span>. </li> 
      <li id="li_4BFA6DC76CE9455EBBC337FD2FE820BF">Você precisa sincronizar IDs com outras fontes de dados organizadas por containers. </li> 
      <li id="li_731DA5D1CBF244F8BEBE57C0E2EBA713">Você precisa sincronizar IDs com fontes de dados em diferentes containers em páginas diferentes no seu domínio. </li> 
     </ul> </p> </td> 
  </tr> 
 </tbody> 
</table>

## Definindo IDs de Contêineres ao Usar o DIL e o `VisitorAPI.js` {#section-f283cb69c8de4348b5316cc4e02a3e9e}

Se você implantou [!UICONTROL DIL] *e* `VisitorAPI.js` na mesma página:

* O código do Serviço de ID do visitante tem prioridade sobre o DIL para sincronizações de ID.
* Defina a configuração `idSyncContainerID` somente no código do Serviço de ID de visitante.

