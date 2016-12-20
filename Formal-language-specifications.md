# Grammar 

package = statement  

statement = simpleStatement | complexStatement  

simpleStatement = ifStatement | forStatement | whileStatement | matchStatement  

complexStatement = 

ifStatement = 'if' condition ['elif' condition]['else' condition]  

condition = numberLiteral numberOperator numberLiteral | stringLiteral stringOperator stringLiteral  



