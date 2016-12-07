Square Root in Scala

object session{
  def newton1(x: Double) ={
  def newton(i:Double, x: Double): Double = 
    if(goodenough(i,x)) i
    else newton(improve(i,x),x)
    
    def goodenough(i:Double,x:Double) = 
      Math.abs( i*i - x)/x < 0.001
      
    def improve(i:Double, x:Double)=
      (i+x/i )/2      
        
    newton(1.0, x)
  }
  
  newton1(2)
}



above can be improved based on visibilty 


object session{
  def newton1(x: Double) ={
  def newton(i:Double): Double = 
    if(goodenough(i)) i
    else newton(improve(i))
    
    def goodenough(i:Double) = 
      Math.abs( i*i - x)/x < 0.001
      
    def improve(i:Double)=
      (i+x/i )/2      
        
    newton(1.0)
  }
  
  newton1(2)
}