def countChange(money: Int, coins: List[Int]): Int = {

      if(money ==0)

        1

      else if(money >0 && !coins.isEmpty)

        countChange(money,coins.tail)+ countChange(money - coins.head,coins)

      else

        0

  }