
    function setupSearch() {
     var l_suchText = g_searchBox.value;
    
     for (var i = 0; i < products.length; i++) {
	  if (products[i].name.toLowerCase().indexOf(l_suchText.toLowerCase())  >= 0) {
			l_results.push(products[i]);
	  }
       }
   
    var l_results_html;
    for (var i = 0; i < l_results.length; i++) {
	   var bild;
	   
	   if (l_results[i].image.length > 0) {
			 bild = '<img src="'+l_results[i].image+'" height="100px">'
	   } else {bild = " "}
	   
	   var buttonAdd = '<button onclick="addProductToTable(' + i + ')">Add</button>';
       
	   l_results_html = l_results_html
	   +"<tr>"+
			"<td>"+l_results[i].name+"</td>"
			+'<td>'+bild+'</td>'
			+"<td>"+l_results[i].price+"</td>"
			+"<td>"+buttonAdd+"</td>"
	   +"</tr>";
	}
   
     searchResultTableBody.innerHTML = l_results_html;
	
        }