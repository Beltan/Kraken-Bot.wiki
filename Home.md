[key]
   [userref] = decision.userref
   [status] -> 99.99% of time will be open, closed or canceled (could be pending in some cases, but I don't think so ¿?)
   [descr]
      [type] -> buy / sell
      [ordertype] -> limit or market (for now)
      [price] -> decision.price
   [vol] -> order volume in coins (not currency)
   [vol_exec] -> volume already executed
   [fee] -> order comission
   [price] -> average execution price (for simulation purposes will be the same as the decision.price unless it is a market order)
