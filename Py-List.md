#lists => collection os items, indexed
#list are mutable

L1=[10,12.5,'python',['a','b']]

print(L1)
print(L1[2])
print(L1[3])

L1[0]=100 #mutable i.e. values can be changes

print(L1)

print(L1[3][1])
print(L1[2][2])

#L1[2][0]='j' #error as the string is immutable
#print(L1)


#add item
L1.append(200) # add at the end 200 value
print(L1)

L1.insert(2,300)
print(L1)

L2=[10,20]

L3=['a','b']

L4=L2+L3
print("L2 :", L2)
print("L2 :", L3)
print("L2+L3 :", L4)

L2.extend(L3) # adds L3 items to L; no new variable reference is created
print("extends L2 with L3",L2)

#L2=L2+L3 => creates new variable reference


#REMOVE
r1=L1.pop() #last item from L1 is removed
print(r1)
r2=L1.pop(1) #index to remove the item
print(r2)

##r3=L1.remove('python') #'python is removed and return value is None'
##print(r3)
##print(L1)


##del L1[0]
##print(L1)

##del L4
##x=10
##del x
##print("print x",x)


#sort / reverse

L5=[10,1,5]
L6=['b','a','c']
L5.sort() #ascending
print("sort", L5.sort())
L5.sort(reverse=True) # descending
print("Reverse",L5.sort(reverse=True))

L1.reverse()

r4=L6.index('b')
r5=L6.count('c')
print("r4, r5", r4,r5)

#Slicing - same as strings
r6=L6[1:]
print(L6)

##L6.clear() #empty the list


#1. Shallow copy (by reference copy)
#copy reference of the source 

L7=[10,20,['a','b']]
L8=L7.copy()

L7.append(30)
print("pre printL7", L7)
L7[2].append('c')
print("printL7", L7)
print("printL8", L8)

import copy
L9=copy.copy(L8)
L8[2].append('d') # both L8 and L( will change
print("printL8", L8)
print("printL9", L9)


#2. Deep Copy (by value copy)
#copy the value to new memory location and new reference will be stored

L10=copy.deepcopy(L9)
print("printL9", L9)
L9[2].append('e')
print("printL9", L9)
print("printL10", L10)




print("END")
