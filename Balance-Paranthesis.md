def balance(chars: List[Char]): Boolean = {
      
      def func(chars: List[Char],open :Int) :Boolean = {
        if(chars.isEmpty ==true){
          open == 0
        } else {
          val h = chars.head
          val n = 
            if(h == '(') open+1
            else if(h==')') open-1
            else open
            
          if(n >=0) func(chars.tail,n)
          else false
        }
      }
      
      
      func(chars,0)
    }