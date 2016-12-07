  def factorial(x:Int)  : Int = 
    if(x == 0 ) 1  else x*factorial(x-1)
    
  def gcd(a:Int,b:Int) :Int = 
    if(b==0) a else gcd(b,a% b)