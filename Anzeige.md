`function showFinalOrder() {`
   `var l_results_html;`
   `var l_summe = 0;`
   `for (var i = 0; i < selectedProducts.length; i++) {`
	   `l_results_html = l_results_html`
	   `+"<tr>"+`
			`"<td>"+selectedProducts[i].name+"</td>"`
			`+"<td>"+selectedProducts[i].price+"</td>"`
	   `+"</tr>";`
	   
	   
	   `l_summe = l_summe + selectedProducts[i].price;`
	`}`
	
	`l_results_html = l_results_html`
	   `+"<tr>"+`
			`"<td><strong>"+selectedProducts.length + " Produkte"+"</strong></td>"`
			`+"<td><strong>"+l_summe+"</strong></td>"`
	   `+"</tr>"`
	
	`orderPreviewTableBorder.innerHTML = l_results_html;`
`}`

`// Helper function, can be used if helpful`
`function addProductToTable(productID) {`
   `selectedProducts.push(l_results[productID]);`
    `g_selectedProductID.innerText = selectedProducts.length + " Produkte im Warenkorb";`
`}`

`function addFunction() {`
   	`selectedProducts.push();`
`}`