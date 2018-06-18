#Strints

a='PERSON'
b="PERSON'S"
c='PERSON\'S'
#c="PERSON\'S"
d='''PERSON'S HEIGHT 170cms'''
e="""PERSON'S HEIGHT 170in" """

print(a,b,c,d,e)

#print("value in a ", c)

path='c:\\train\\test.py'
path1=r'c:\train\test.py'
print("Path", path)
print("Path1", path1)

f='WEL COME'
#f W E L   C O M E
#  0 1 2 3 4 5 6 7

print("f value ",f)

print(f[0])

#Strings are also immutable

#f[0]='X' # this will thro error "TypeError: 'str' object does not support item assignment"

#Substring / slicing

print(f[1:6])
print(f[:6])
print(f[4:])

print(f[:])

g=f[:]
print(g)
print(f[:])

#Step or Stride

print("Step/Stride", f[1:6:1])
print("Step/Stride", f[1:6:2]) #EO
print("Step/Stride", f[::3]) #WM
print("Step/Stride", f[::2]) #WLCM

print("Step/Stride Reverse", f[6:1:-1]) #MOC L
print("Step/Stride Reverse", f[7:1:-1]) #MOC L

print("Step/Stride Reverse", f[::-1]) #EMOC LEW

print("Step/Stride Reverse", f[::-2]) #EO E

#last char of the str
print(f[-1])#E it has -ve index

#last 4 char of the str
print(f[-4:])#COME

print(f[-1:-5:-1])#EMOC last 4 char in reverse order

print(len(f))


print("---END---")
