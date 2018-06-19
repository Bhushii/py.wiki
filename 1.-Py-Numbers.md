#Numbers
#Strings
#List
#Tuple
#Dictionary
#Sets


''' for comments'''
print('variables')

a=10 #int Dynamically creates int object "a" and assign 10 to it
b=12.5 #float
c=0b1010 #bin
d=0x123 #hex
e=0o12 #oct


print(a)
print(b)
print(c)
print(d)
print(e)
print(a+b)

print('1. Num Demo')
print("2. Num 'Demo'")
print("3. Num 'Demo'")
print("4. 'Num Demo'")
print("5. ""Num Demo""")
print('6. Num "Demo"')
print("Values", a,b,c,d,e)
print("Values", a,b,c,d,e, sep='|')
print("Values", a,b,c,d,e, sep='|', end='xyz') #file=?, flush=?
print("Addition of a + b ", a+b)
print('End')

a=100
#numbers are immutable meaning only obj are created they cannot be changes
# here the a will refer to 100 and 10 will remain as it is. So 10 goes to GCollection
b=a
#copy the reference. b will also point to a location where 100 is stored
a=200
print("a and b", a,b)

f=100
#process of cleaning is called Automatic Garbage Collection


