# Welcome to the jporm wiki!

JPO is a extremely lightweight pojo persistent layer. It permits to persist java bean to DB tables in a easy and natural way.
JPO purpose is not to be a replacement for JPA or Hibernate-like technologies. Lovers of such a tools should stay with them. On the contrary it tries to fill the gap between too low level db interactions based on manual SQL writing and too high level db interactions technologies (e.g. JPA) that completely hide the detail of what is happening.

JPO main objective is to map Plain Old Java Objects to db tables. There are no such concepts like stateful entities or entity life cycle. Create a bean, save it, load it, update it, serialize it, marshal it to json then modify it the unmarshal it and update it, and so on.

JPO generates the needed SQL code based on the pojo structure.

## JPO's two flavours: blocking and NON-BLOCKING!
JPO has two main flavours:
- JPO-RM: the old good jpo baby that's powering many of my company's projects in currently in production;
- JPO-RX: the new, NON-BLOCKING by design fashion of JPo.

Reactive programming is progressively ruling the world. The current db persistence solutions are natively blocking. JPO brings non-blocking programming to the database persistence world.
Have a look at the non-blocking API:

## JPO plays fine with vertx3
Have you ever used Vertx? You should not try if are afraid of falling in love with it!
JPO-RX, the non-blocking baby, can Vertx under the hood to reach incredible performance levels!
Check out to use JPO with Vertx3 here:


## JPO plays fine with Spring
JPO-RM can use the excellent Spring JdbcTemplate as db access provider. When configured this way, all Spring annotations (e.g. @Transactional, etc...) apply to JPO itself.
Know more about JPO and Spring here: