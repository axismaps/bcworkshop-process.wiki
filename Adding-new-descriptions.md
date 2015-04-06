1. Set text in process table of database

### Templating system

The template being used can be found in `bcworkshop-process/js/template.js`.  

The system will use the query portion as a SQL query on the database. The result of the query will be returned as a series of key:value pairs where the key is the name of the column in the table OR is the alias provided in the query (e.g. `AS text` in this query: `"SELECT regexp_replace( text, E'[\\n\\r]+', '<br /><br />', 'g' ) AS text FROM process INNER JOIN neighborhoods ON neighborhoods.id = neighborhood"`).  

The system then compiles html from the header, style, and footer sections of the template.

**Header** Standard html  
**Style** An array of objects where `data` is the name of the key noted above and `format` the html that the data will be inserted into. Anywhere there is `||data||`, the system will replace it with the information returned from the database.  
**Footer** Standard html  

The final result is html that is injected into the `aside` in `index.html`.

*Note:* look at `/bcworkshop-services/js/template.js` for more complicated examples.