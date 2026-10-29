---
description: Os navegadores usam o CORS (Cross Origin Resource Sharing, Compartilhamento de recursos de várias origens) para solicitar recursos de um domínio diferente do atual. O Serviço de ID de visitante é compatível com os padrões CORS que permitem solicitações de recursos do lado do cliente e entre pontos de origem. O Serviço de ID de visitante reverte solicitações JSONP em navegadores antigos ou incompatíveis com o CORS.
keywords: Serviço de ID de visitante
title: Suporte para CORS no serviço de ID de visitante da Adobe
exl-id: 0e8ffe85-8d1f-42a0-aae3-a2b3b28c7bce
TQID: https://experienceleague.adobe.com/eix2FaBue-Nf--wGzg5jBqB93QGIWtbM78Efjd8QZWM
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
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
source-git-commit: 09ee359440c122702a6ce83708c98af3862c9cc9
workflow-type: tm+mt
source-wordcount: 639
ht-degree: 64%

---

# Suporte para CORS no serviço de ID de visitante da Adobe {#cors-support-in-the-experience-cloud-id-service}

Os navegadores usam o CORS (Cross Origin Resource Sharing, Compartilhamento de recursos de várias origens) para solicitar recursos de um domínio diferente do atual. O Serviço de ID de visitante é compatível com os padrões CORS que permitem solicitações de recursos do lado do cliente e entre pontos de origem. O Serviço de ID de visitante reverte solicitações JSONP em navegadores antigos ou incompatíveis com o CORS.

## Problemas com políticas de mesma origem e solicitações do serviço de ID do visitante {#section-6608cf46d27143eeaeabacaa6aa14e8e}

As políticas de mesma origem são controles ou restrições de segurança aplicadas por um navegador. Quando aplicado nesse nível, o próprio navegador da web determina se uma solicitação de recursos feita de uma página para outra será permitida ou bloqueada. Para determinar se uma solicitação tem a mesma origem, o navegador compara:

* Identificadores de recursos uniformes (URIs)
* Nomes de host (por exemplo, `http://www.my-webpage-example.com`)
* Números de porta (por exemplo, porta 80 e 440 para solicitações HTTP e HTTPS)

O navegador permite que uma solicitação seja bem-sucedida se ambas as páginas compartilharem essas características e bloquearem solicitações de recursos.

## O CORS soluciona problemas com políticas de mesma origem {#section-76c87ec3295d447bab220c84f138c235}

O CORS fornece uma maneira segura e eficaz de solicitar recursos em diferentes domínios. A especificação do CORS inclui um conjunto de cabeçalhos HTTP que os navegadores usam para enviar, receber e avaliar solicitações de recursos. A avaliação de uma solicitação de recursos é chamada de *`preflight check`*. Essa verificação permite que navegadores e servidores determinem quais solicitações são permitidas ou bloqueadas. A verificação de comprovação é transparente para o aplicativo, a API ou o script que solicita um recurso. Dois cabeçalhos importantes no processo de solicitação de recursos incluem:

* `Origin`: um cabeçalho de solicitação que identifica a origem de uma solicitação.
* `Access-Control-Allow-Origin`: um cabeçalho de resposta que indica se um recurso pode ser compartilhado com o solicitante.

Vamos analisar como esses cabeçalhos funcionam. Neste exemplo, considere uma empresa de serviços financeiros que implementou o Serviço de ID de visitante no site `www.finance-website.com`. A tabela a seguir define como a solicitação do CORS e os cabeçalhos de resposta verificam o acesso a um recurso.

<table id="table_B004ACF52B5A4D33B1DCF7EA77BE4E6D"> 
 <thead> 
  <tr> 
   <th colname="col1" class="entry"> Ação </th> 
   <th colname="col2" class="entry"> Descrição </th> 
  </tr> 
 </thead>
 <tbody> 
  <tr> 
   <td colname="col1"> <p> <b>Solicitação</b> </p> </td> 
   <td colname="col2"> <p>Enquanto a página da empresa de finanças é carregada, o navegador faz uma solicitação para <span class="codeph">dpm.demdex.net</span>. Essa é uma chamada para o domínio dos servidores de coleta de dados (DCS) usados pelo Serviço de ID do visitante. Essa solicitação entre domínios inclui o cabeçalho: </p> <p> 
     <ul class="simplelist"> 
      <li> <code> Origin:https://www.finance-website.com</code> </li> 
     </ul> </p> </td> 
  </tr> 
  <tr> 
   <td colname="col1"> <p> <b>Resposta</b> </p> </td> 
   <td colname="col2"> <p>A resposta do domínio DCS inclui esses cabeçalhos que dão ao site da empresa financeira acesso aos recursos necessários: </p> <p> 
     <ul class="simplelist"> 
      <li> <span class="codeph"> Controle de acesso com permissão de origem: https://www.finance-website.com</span> </li> 
      <li> <span class="codeph"> Controle de acesso com permissão de credenciais: true</span> </li> 
     </ul> </p> </td> 
  </tr> 
 </tbody> 
</table>

Consulte também [useCORSOnly](../library/function-vars/use-cors-only.md#reference-8a9a143d838b48d6b23329b84b13e1fa).

## Outros benefícios de uso do CORS {#section-6f44f30694c44f95bf9854b8a2af8449}

A tabela abaixo descreve algumas das vantagens que o CORS oferece aos clientes que usam o Serviço de ID de visitante.

<table id="table_AEB51A263D454F90B66E8C8D0513CF79"> 
 <thead> 
  <tr> 
   <th colname="col1" class="entry"> Benefícios </th> 
   <th colname="col2" class="entry"> Descrição </th> 
  </tr>
 </thead>
 <tbody> 
  <tr> 
   <td colname="col1"> <p><b>Maior segurança</b> </p> </td> 
   <td colname="col2"> <p>O CORS usa <a href="https://developer.mozilla.org/pt-BR/docs/Web/API/XMLHttpRequest" format="https" scope="external"> XMLHttpRequest</a> para solicitar e transferir dados. Esse método é mais seguro do que uma solicitação JSONP. Ela garante que não há como executar JavaScript arbitrário, que pode estar contido na resposta do DCS. A carga de resposta XMLHttpRequest do CORS é analisada pela JavaScript do Serviço de ID de visitante e não é simplesmente executada em uma função de retorno de chamada. </p> <p> <p>Observação: para aceitar cookies, o objeto <span class="codeph">XMLHttpRequest</span> precisa ter a propriedade <span class="codeph">withCredentials</span> definida como <span class="codeph">true</span>. Essa propriedade é compatível com Chrome, Firefox, Internet Explorer (v10+), Opera e Safari. </p> </p> </td> 
  </tr> 
  <tr> 
   <td colname="col1"> <p><b>Melhorias de desempenho</b> </p> </td> 
   <td colname="col2"> <p>O CORS ajuda a melhorar o desempenho porque: </p> 
    <ul id="ul_EC3A178003A94D70883B914050D7C464"> 
     <li id="li_F8B44352BFBB46CDBD07AE40B9F2D0EC">O navegador gerencia solicitações de recursos. O processo de solicitação é transparente para o Serviço de ID do visitante. </li> 
     <li id="li_C63E43A4CAB84210AB6A39100E5864BE">Diferente de solicitações JSONP assíncronas, o navegador não tira a prioridade e coloca solicitações CORS em fila. </li> 
     <li id="li_1A2A15F591B84D1BAED3CFAB391EEBEC">O Serviço de ID de visitante responde de forma permissiva. Ou seja, quando uma URL é passada como <span class="codeph"> Origem</span>, o Serviço de ID de Visitante concede à página o acesso aos recursos necessários. </li> 
    </ul> </td> 
  </tr> 
 </tbody> 
</table>

