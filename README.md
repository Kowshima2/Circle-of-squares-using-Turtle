# Circle-of-squares-using-Turtle
import turtle
x = turtle.Turtle()

def square(angle):
    x.forward(100)
    x.right(angle)
    x.forward(100)
    x.right(angle)
    x.forward(100)
    x.right(angle)
    x.forward(100)

    x.right(angle + 10)

for i in range(36):
    square(90)

turtle.done()

output:

<img width="391" height="291" alt="image" src="https://github.com/user-attachments/assets/880d6a62-2c53-42b4-9d98-8dce71fcaa19" />
