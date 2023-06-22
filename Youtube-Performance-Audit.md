# Analyseer deze Metrics:
![Screenshot 2023-06-20 at 22 36 41 copy](https://github.com/D-spacezero/performance-matters-performance-audit/assets/112856412/c1b30d32-c34c-414a-b52c-5fb151a04de4)


***


## Largest Contentful Paint (LCP)

<img width="311" alt="Screenshot 2023-06-20 at 22 46 07" src="https://github.com/D-spacezero/performance-matters-performance-audit/assets/112856412/65de15e5-6053-4c49-8584-9a3c40a23472">


Voor de LCP gaf PageSpeed een score onder de 2,5 seconden in het groen zonder verbeterpunten.

***

## Cumulative Layout Shift (CLS)

<img width="311" alt="Screenshot 2023-06-20 at 22 45 52" src="https://github.com/D-spacezero/performance-matters-performance-audit/assets/112856412/f7905455-6772-43b0-a0d7-24b613694582">

￼
Voor de CLS gaf PageSpeed een score onder de 0,1 in het groen zonder verbeterpunten.

***

## First Contentful Paint (FCP)

<img width="311" alt="Screenshot 2023-06-20 at 22 46 51" src="https://github.com/D-spacezero/performance-matters-performance-audit/assets/112856412/76c2b56a-50bf-441f-afa4-e7290ea704e1">

￼
Voor de CLS gaf PageSpeed een score onder de 1,8 seconden in het groen zonder verbeterpunten.

***

## Speed Index (SI)

<img width="460" alt="Screenshot 2023-06-20 at 22 49 00" src="https://github.com/D-spacezero/performance-matters-performance-audit/assets/112856412/865036da-940c-4868-98b2-2670f1d35293">


Voor de SI gaf PageSpeed een score van 4,3 seconden. Dit is boven de 3,4 seconden nodig voor groen. Er is spraken van overmatig gebruik van DOM nodes op de site. Ruim 6000 waar Page speed al een waarschuwing geeft bij 800 nodes en een error bij 1400. Verhelp dit door op de website enkel DOM nodes aan te maken wanneer echt nodig en de oude DOM elementen te laten verdwijnen wanneer ze niet langer nodig zijn.

<img width="515" alt="Screenshot 2023-06-20 at 22 49 51" src="https://github.com/D-spacezero/performance-matters-performance-audit/assets/112856412/6ae061cd-b9d0-4a03-8941-ea6317d6c3f8">
<img width="952" alt="Screenshot 2023-06-20 at 22 51 29" src="https://github.com/D-spacezero/performance-matters-performance-audit/assets/112856412/1ecaeb1e-f41d-498f-b9ee-cde79c6ce53b">

https://developer.chrome.com/docs/lighthouse/performance/speed-index/?utm_source=lighthouse&utm_medium=lr
https://developer.chrome.com/docs/lighthouse/performance/dom-size/?utm_source=lighthouse&utm_medium=lr

***

## Total Blocking Time (TBT)

<img width="463" alt="Screenshot 2023-06-20 at 22 48 37" src="https://github.com/D-spacezero/performance-matters-performance-audit/assets/112856412/003c0f07-fdff-4091-b22e-30362f991750">


Voor de TBT gaf PageSpeed een score van 1.440 mili seconden. Dit is ver boven 200 mili seconden (nodig voor groen). Het probleem ligt hem in het manier waarop Javascript gebruikt word op de site. Misschien nog eens daarop in duiken en kijken of dat anders kan.

<img width="517" alt="Screenshot 2023-06-20 at 22 51 56" src="https://github.com/D-spacezero/performance-matters-performance-audit/assets/112856412/2bdc2fa5-08d4-4346-9d42-b4b2010c9423">

<img width="721" alt="Screenshot 2023-06-20 at 22 52 44" src="https://github.com/D-spacezero/performance-matters-performance-audit/assets/112856412/f3493aca-36e5-49b2-8069-9720b246550a">

￼
https://developer.chrome.com/docs/lighthouse/performance/lighthouse-total-blocking-time/?utm_source=lighthouse&utm_medium=lr
