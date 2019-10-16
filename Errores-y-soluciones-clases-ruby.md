En este wiki dejare los tipos de errores y las soluciones que vayan apareciendo con las clases:


### #1 error - no implicit conversion of Integer into String (TypeError):

nombre_persona = "ricardo"
edad_persona = 31

puts "me llamo " + nombre_persona
puts "tengo la de edad de " + edad_persona + " años"


Solución: el error que salta es porque al imprimir la cadena tengo una variable de tipo numérico por lo que me pide pasar esta variable a tipo string. Por lo que, debo transformar la variable utilizando el método **.to_s**

puts "me llamo " + nombre_persona
puts "tengo la de edad de " + edad_persona.to_s+ " años"


### #2  undefined local variable or method `text' for main:Object (NameError)

texto = '  es un texto con espacios   '

puts text.strip()

solución: Este error se origina por que intento llamar a la variable con un nombre que no he definido inicialmente. Por lo tanto 
puts texto.strip()

### #3 syntax error, unexpected =>, expecting end-of-input

states = {
 'Santiago' => 'Scl'
 'Concepcion' => 'Co'
}

puts states['Santiago']

solución: Este problema aparece ya que al escribir un hash debe tener la coma "," que separe cada par key value

states = {
 'Santiago' => 'Scl',
 'Concepcion' => 'Co'
}

### #4 wrong number of arguments (given 1, expected 2) (ArgumentError)

def test(x, y)
    puts x + y
end

test(5)

solución: Lo que sucede aquí y lo que el error me dice es que has dado un argumento pero espera un segundo argumento, si bien lo puedes pasar al llamar al método test. existen parámetros por default que los colocas dentro del parámetro directamente en el método.

def test(x, y = 1)
    puts x + y
end

test(5)


### #5 syntax error, unexpected end-of-input, expecting end

def buscamin(a, b, c)
    if a > b or a > c
        return a.to_s + ' se cumple'
    elsif b > a or b > c
        return b.to_s + ' se cumple'
    else
        puts c.to_s + ' se cumple'
   
end

puts buscamin(2, 4, 1)

solución: Esto se origina por que el condicional if no ha sido cerrado con la palabra end al final del bloque
por le que estallara ese error. por lo que se puede arreglar agregando end al final del statement

def buscamin(a, b, c)
    if a > b or a > c
        return a.to_s + ' se cumple'
    elsif b > a or b > c
        return b.to_s + ' se cumple'
    else
        puts c.to_s + ' se cumple'
    end
end

puts buscamin(2, 4, 1)

