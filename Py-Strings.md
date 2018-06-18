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

# ==========METHODS in String Class=============

#startswith()
r1=f.startswith('WEL')
#returns TRUE of the string starts with WEL
#True, False boolean value

#endswith
r2=f.endswith('COME')

#isupper()
r3=f.isupper()


#upper()
r4=f.upper()
print("upper",r4)

#islower()
r5=f.islower()
print("islower",r5)

#islower()
r6=f.islower()
print("islower",r6)

r7=f.istitle()
print("istitle",r7)

r8=f.title()
print("title", r8)

#isspace()
g='  '
r9=g.isspace()
print("isspace",r9)
print("---END---")

#isdigit()
h='123'
r10=h.isdigit()
print("isdigit",r10)

#isalpha()
i='abc'
r11=i.isalpha()
print("isalpha",r11)

#isalnum()
j='abc123'
r12=j.isalnum()
print("isalnum",r12)


r13=f.count('E')
print("count a char",r13)

#r14=f.index('X') #if not found, error substr not found
#print("index",r14)

r15=f.find('X') #if not found returns -1
print("find", r15)

r16=f.index('E',3) # search from 3 index onwards
print("find", r16)

k='    wel    come    '
r17=k.strip() # removes extra spaces
r18=k.lstrip()
r19=k.rstrip()

print("Strip", r17, r18, r19, sep='\n')


l='[wel[co]me]'
r20=l.strip('[]')
r21=l.lstrip('[')
r22=l.rstrip(']')
print("Strip", r20, r21, r22, sep='\n')


r23=f.replace('E','e')
print("replace a char",r23)

r24=f.split()

r25=f.split('E')
print(f)
print("Split", r24, r25)

x=10
y=20
z=x+y

r26='addition of x&y is z'
print(r26)

r27='addition of {1} & {0} is {2}'.format(x,y,z)
print(r27)

#.join puts , in between each character
r28=','.join(f) 
print("join",r28)

