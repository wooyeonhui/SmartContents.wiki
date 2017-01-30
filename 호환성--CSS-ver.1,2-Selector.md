# CSS ver 1,2 Selector 

## ver 1 Selector
1. .class
2. #id
3. element
4. element, element
5. element_element
6. :active
7. ::first-letter
8. ::first-line
9. :hover

## ver 2 Selector
1. * (Selects all elements) 
2. element > element
3. element + element
4. [attribute]   ex)[target]
5. [attribute = value]  ex)[target=_blank]
6. [attribute ~= value]  ex)[title~=flower]
* Selector all elements with a title attribute containing the word "flower"
7. [attribute|=value]  ex)[lang|=en]
* Selector all elements with a lang attribute value starting with "en" 
8. ::after  ex) p::after
* Insert something before the content of each <p> element
9. ::before    ex)p::before
* Insert something before the content of each <p> element
10. :first-child  ex)p:first-child
* Selector every <p> element that is the first child of its parent
11. :focus   ex)input:focus 
* Selects the input element that which has focus

