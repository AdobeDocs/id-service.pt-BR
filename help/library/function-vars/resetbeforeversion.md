---
description: Essa configuração permite limpar ECIDs órfãs ou obsoletas (ECIDs) com base na versão do Serviço de ID de visitante que está sendo atualizado.
keywords: Serviço de ID de visitante
title: resetBeforeVersion
exl-id: 9fa40baa-433d-4f16-824b-521948a92a4b
TQID: https://experienceleague.adobe.com/5aqi7F5QkybjotjVMJgDWCchFw1XOYa6qPOSUzDyeqE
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
source-wordcount: 257
ht-degree: 41%

---

# resetBeforeVersion{#resetbeforeversion}

Essa configuração permite limpar ECIDs órfãs ou obsoletas (ECIDs) com base na versão do Serviço de ID de visitante que está sendo atualizado.

Fornecer a versão do Serviço de ID do visitante como o valor da variável `resetBeforeVersion` fará com que as ECIDs desatualizadas sejam apagadas das IDs do lado do cliente.

Algumas condições, como tempo limite de sessão, às vezes podem resultar na geração de uma ID do lado do cliente sem a obtenção bem-sucedida de uma ID do lado do servidor pelo Serviço de ID de visitante. Quando isso acontece, uma ID do lado do cliente órfã é rastreada pelo Serviço de ID do visitante sem poder ser rastreada entre os domínios ou sincronizada corretamente com outras soluções. O comportamento compara a versão no cookie AMCV atual com o valor de `resetBeforeVersion`. Se o cookie não existir ou sua versão for anterior (mais antiga) à versão mais recente de `resetBeforeVersion`, o cookie AMCV será removido e o Serviço de ID do visitante solicitará uma nova ECID.

Para os visitante que possuem cookies Demdex de terceiros em seus navegadores, a ECID é verificada para ver ele foi gerado corretamente usando a UUID no cookies Demdex. Se a verificação for verdadeira, a nova ECID será a mesma e o visitante será considerado novo. Se, por algum motivo, a ECID que está sendo apagada não tiver sido gerada usando o cookie Demdex ou se não houver um cookie Demdex, o visitante receberá uma nova ECID e será considerado novo.

**Sintaxe:** `resetBeforeVersion = "3.3"`

**Amostra de código**

```js
//Call the Visitor ID Service 
var visitor = Visitor.getInstance ("INSERT-IMS-ORG-ID-HERE", { 
  
    //Same as s.trackingServer 
    trackingServer: "Insert tracking server here ", 
  
    //Same as s.trackingServerSecure 
    trackingServerSecure: "Insert secure tracking server here", 
  
    //For CNAME support only. Exclude these variables if you're not using CNAME 
    marketingCloudServer: "Insert tracking server here", 
    marketingCloudServerSecure: "Insert secure tracking server here", 
  
    //Changing the version 
    resetBeforeVersion: "3.3" 
});
```

