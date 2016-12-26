  def factorial(x:Int)  : Int = 
    if(x == 0 ) 1  else x*factorial(x-1)
    
  def gcd(a:Int,b:Int) :Int = 
    if(b==0) a else gcd(b,a% b)

def factorial(x:Int,res :Int)  : Int = 
    if(x == 0 ) res  else factorial(x-1,x*res)



  def febo(n :Int): Int = {
    
    if(n <= 2)
      1
    else
      febo(n-1)+febo(n-2)
  }