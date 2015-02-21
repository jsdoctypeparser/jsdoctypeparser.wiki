```
typeExpr = ( typeName / memberType / parenthesisTypeExpr / unionTypeExpr / variadicTypeExpr / recordTypeExpr / optionalTypeExpr / nullableTypeExpr / notNullableTypeExpr / moduleType / genericTypeExpr / functionTypeExpr )

typeName = 1*typeNameChar
typeNameChar = ( ALPHA / DIGIT / "_" )

memberType = memberType "." typeName

parenthesisTypeExpr = "(" typeExpr ")"

unionTypeExpr = typeExpr "|" typeExpr

variadicTypeExpr = "..." typeExpr ; Be more restricted

recordTypeExpr = "{" recordKeyExpr ":" typeExpr "}"
recordKeyExpr = ( quotedRecordKey / bareRecordKey )
quotedRecordKey = DQUOTE *( ALPHA / DIGIT / "_" / " " / "." / "-" ) DQUOTE
bareRecordKey = 1*( ALPHA / DIGIT / "_" )

optionalTypeExpr = ( optionalTypeExprJsdocFlavored / optionalTypeExprClosureFlavored / optionalTypeExprClosureFlavoredDeprecated )
optionalTypeExprClosureFlavored = typeExpr "="
optionalTypeExprClosureFlavoredDeprecated = "=" typeExpr
optionalTypeExprJsdocFlavored = "[" typeExpr "]"

nullableTypeExpr = ( nullableTypeExprClosureFlavored / nullableTypeExprClosureFlavoredDeprecated )
nullableTypeExprClosureFlavored = "?" typeExpr
nullableTypeExprClosureFlavoredDeprecated = typeExpr "?"

notNullableTypeExpr = "!" typeExpr

moduleType = ( bareModuleType / quotedModuleType )
bareModuleType = modulePrefix ":" 1*unambigousFilePathChar
quotedModuleType = modulePrefix ":" DQUOTE 1*ambigousFilePathChar DQUOTE

modulePrefix = "module"
unambigousFilePathChar = ( ALPHA / DIGIT / "_" / "-" / "~" / "/" / ":")
ambigousFilePathChar = ( unambigousFilePathChar / "."  / SP / "(" / ")" / "<" / ">" / "[" / "]" / "{" / "}" )

genericTypeExpr = ( genericTypeExprClosureFlavored / genericTypeExprEcmaFlavored / genericTypeExprJsdocFlavored )
genericTypeExprClosureFlavored = typeExpr "<" typeExpr ">"
genericTypeExprEcmaFlavored = typeExpr ".<" typeExpr ">"
genericTypeExprJsdocFlavored = typeExpr "[]"

functionTypeExpr = "function("  [ paramPart ] ")" [ returnedTypeExpr ]
returnedTypeExpr = ":" typeExpr
paramPart = ( typeExpr / contextTypeExpr / constructionTypeExpr ) *[ "," typeExpr ] [ variadicParamTypeExpr ]
contextTypeExpr = "this:"
constructionTypeExpr = "new:"
variadicParamTypeExpr = "..." typeExpr
```