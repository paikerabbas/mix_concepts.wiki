convert text from camel case to snake case in java using the google grave library


```
            // conver from sanke to camel case
            CaseFormat.LOWER_UNDERSCORE.to(CaseFormat.LOWER_CAMEL, "camel_case");

            // convert from camel to snake case
            CaseFormat.LOWER_CAMEL.to(CaseFormat.LOWER_UNDERSCORE, "yourTextHere");
````