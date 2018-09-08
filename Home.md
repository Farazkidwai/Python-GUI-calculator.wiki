Welcome to the Python-GUI-calculator wiki!

So we are not going to waste much time and start writing code in python:

from tkinter import *


def calculations():
        print ("\n")
        cal = float(suhaib_laiq.get())
        tuck = float(horn.get())
        operator = str(tuc.get())
        if (operator == "*"):
            result = cal * tuck
            print(result)
        if (operator == "+"):
            result = cal + tuck
            print (result)
        if (operator == "-"):
            result = cal - tuck
            print (result)
        if (operator == "/"):
            result = cal / tuck 
            print (result)
        if (operator == "%"):
            result = (cal/100)*tuck
            print (result)
  
       
        
    

win = Tk()
win.title("calculator made by faraz")

suhaib_laiq = StringVar()
tuc = StringVar()
horn = StringVar()

label = Label(win,text = "enter two numbers",font = 50,fg = "white",bg = "red")
label.grid(row =1,column=6)

label = Label(win,text = "                          ")
label.grid(row = 4,column = 6)

entry1 = Entry(win,textvariable = suhaib_laiq,justify = "center") 
entry2 = Entry(win,textvariable = tuc,justify = "center")
entry3 = Entry(win,textvariable = horn,justify = "center")
entry1.grid(row=3,column=6)
entry2.grid(row=3,column=7)
entry3.grid(row=3,column=8)

label = Label(win,text='                                       ')
label.grid(row = 4,column =  6)
bu = Button(win,text = "calculate",command = calculations)
bu.grid(row=5,column=7)

qwrt = Button(win,text = "QUIT",command = win.destroy)
qwrt.grid (row=6,column = 8)



win.mainloop()




Now if you copy and paste this code in your python script you will see a calculator ready 