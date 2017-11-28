Welcome to the JS wiki!

Convert JSON 

     function callback(pText) 
     {
      array = JSON.parse(pText);
      g_status.innerText = products.length+ " Produkte gefunden";  
     
      g_div_step2.removeAttribute("class");
        
      }

//Lade File on click 
     function loadProducts() {
        var url = " ";
        var l_count;
     
       g_status.innerText = "Loading..."; //Setze Ladestatus 

      
     ajax(url, callback);
      }

//Ajax ladefunktion 
       function ajax(resourceName, callback) {
	
	xhr = new XMLHttpRequest();
    
	xhr.onreadystatechange = function(){
        if (xhr.readyState==4)
        {
            if (xhr.status==200)
            {
                callback(xhr.responseText);
            }
            else
            {
                alert("Problem retrieving data!");
            }
        }
    };
    
	xhr.open("GET", resourceName, true);
    xhr.send("");
}

