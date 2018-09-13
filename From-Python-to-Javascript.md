# Python is a great language, but Javascript is too. I will show

## Functions

````python
def what_the_f(the_f):
  return str(the_f) + 'is fine'

lambda the_f : str(the_f) + 'is_fine'
````

````javascript
function whatTheF(theF){
  return String(theF) + 'is fine';
}

(theF) => String(theF) + 'is fine';
````

## for loops & family

````python
for element in elements_list:
  print('elemenelement', element)
````

````javascript
for (let element in elementsList){ // this is tricky
  console.log('elemenelement', element);
}

for (let element of elementList){
  console.log('elemenelement', element);
}

// this is useful for HTMLCollection which is tricky
for (let i = 0; i < elementList.length; i++){

}
````

##