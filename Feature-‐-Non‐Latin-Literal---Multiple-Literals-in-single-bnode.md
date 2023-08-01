There is a need to allow multiple literals with the same predicate to enable non-latin cataloging in BF 2.0 In Marva you can add a second literal in some fields that allow you to enter another literal which you can then change the language of, for example the interface for title allows you add a second literal:

![image](https://github.com/thisismattmiller/marva-quartz/assets/1336458/547ec72d-40cb-4e63-b965-052ad2d3b1a8)


In BF 2.0 this would become this blank node:

```
  <bf:title>
   <bf:Title>
    <bf:mainTitle>Naqsh-i Yahūd dar ishghāl-i ʻIrāq</bf:mainTitle>
    <bf:mainTitle xml:lang="fa-arab">نقش يهود در اشغال عراق</bf:mainTitle>
   </bf:Title>
  </bf:title>
```

In the BF Pilot we only really used this feature in two components, the title and provision activity on the instance:
![image](https://github.com/thisismattmiller/marva-quartz/assets/1336458/75361d43-79f1-48d1-bb4c-87966dc7ffa8)


