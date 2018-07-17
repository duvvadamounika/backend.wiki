Welcome to the backend wiki!
import htmlfile
         
fantasy_html = htmlfile.htmlFile('C:\\Stories\\Fantasy\\archive.html')
fantasy_html.extractall('C:\\Library\\Stories\\Fantasy')
 
fantasy_html.close()