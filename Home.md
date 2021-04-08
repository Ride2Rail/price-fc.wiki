# Feature collector "price-fc"
***Version:*** 1.0

***Date:*** 08.04.2021

***Authors:*** Ľuboš Buzna (lubos.buzna@fri.uniza.sk); Milan Straka (milan.straka@fri.uniza.sk)

***Address:*** University of Žilina, Univerzitná 8215/1, 010 26 Žilina, Slovakia
# Description 

The "price-fc" feature collector is  a module of the **Ride2Rail Offer Categorizer** responsible for computation of the following determinant factors: ***"total_price"***, ***"ticket_coverage"*** and
 ***"can_share_cost"***.

**Computation is composed of four phases:**

***Phase I:***   Extraction of data required by price-fc feature collector from the cache. A dedicated procedure defined for
            this purpose in the unit ***"cache_operations.py"*** is utilized.

***Phase II:***  Use the external service to convert prices to EUR (if needed). A class collecting external data has been
            implemented in the module ***"exchange_rates.py"***.

***Phase III:*** Compute values of weights assigned to "price-fc" feature collector. For aggregation of data at the tripleg level and for
            normalization of weights a dedicated procedure implemented in the unit ***"normalization.py"*** are utilized.
            By default "z-scores" are used to normalize data.

***Phase IV:*** Storing the results produced by "price-fc" to cache. A dedicated procedure defined for
            this purpose in the unit ***"cache_operations.py"*** is utilized.
