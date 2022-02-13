###  Na analyseer de opdracht ,ik denk om een nette, simple , comfortable en formal visitekaartje. Om dit idee to implementeren ,  ik ben volgende strategie volgen :

1. Houd de design simple.

2. Gebruik duidelijke kleuren die leesbaar en comfortabel voor ogen.

3.Responsive .

4.schets om nieuwe ideeën te verkennen


### Ik gebruik :
* HTML
* CSS
* JS

### Hulpmiddel:
* Vs code
* Fgma 
* Paper schets
### Fetching:
Het is nieuwe uitdagingen voor me daarom zoek ik op internet en youtub om fetching API te leren. 

const api="https://tribe.api.fdnd.nl/v1/member"

const h1 =document.querySelector('h1')
get()
async function get(){
 
    const response= await fetch(api)
    const data = await response.json()
    printData(data)
  console.log(data.data)
   
 
}
 
function printData(data){
 
  h1.innerHTML= data.data[2].name + ' ' + data.data[2].surname
 
 
}
 


