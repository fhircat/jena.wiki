#jena-shex dev wiki

## participants
* [Iovka Boneva](https://github.com/iovka)
* [Claude Nanjo](https://github.com/cnanjo)
* [Eric Prud'hommeaux](https://github.com/ericprud)

## branches
* dev branch: [refactor-ast](https://github.com/fhircat/jena/tree/refactor-ast). This was the 1st step and we never renamed
* [main](https://github.com/fhircat/jena/tree/main) is kept in synch with [upstream](https://github.com/apache/jena) main
* [refactr-ast_ShExMap-manifest](https://github.com/fhircat/jena/tree/refactor-ast_ShExMap-manifest): start on ShExMap implemebntation.
  * + [ShExPathCalculator](https://github.com/apache/jena/compare/main...fhircat:jena:ShExMap-manifest?expand=1#diff-74dbb2c1f1d7f69cda1d4a3a3b64eb298bfcf7ede6650a47268e3377f31d9598)
  * test with io.shex.jena.shexmap.manifest.ShExMapManifestTest
* [refactor-ast_SemActs](https://github.com/fhircat/jena/tree/refactor-ast_SemActs): passes semActs list to ShapeExpr; prettier ShexParseException in Shex
* [add-base-to-PrefixMapping](https://github.com/fhircat/jena/tree/add-base-to-PrefixMapping): add BASE to PrefixMapping for use in QueryShapeMap (it already has the prefixes)
* [add-base-to-PrefixMapping-and-PrefixMap](https://github.com/fhircat/jena/tree/add-base-to-PrefixMapping-and-PrefixMap): add BASE to PrefixMapping and its less fancy cousin PrefixMa[

## visitors
ShEx visitors are split across three interfaces to cover ShapeExprs, TripleExprs, and NodeConstraints. The name VoidShapeExprVisitor is inspired by the [javaparser Void* visitors](https://github.com/javaparser/javaparser/tree/master/javaparser-core/src/main/java/com/github/javaparser/ast/visitor). We intend to create Modifier* visitors as well. 

## misc TODO
### ericP
* org/apache/jena/shex/eval/ShapeEval.java(152): - super.visit(tripleConstraint);
* 