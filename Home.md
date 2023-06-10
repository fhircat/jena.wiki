jena-shex dev wiki
---
A wiki coordinating the update of jena-shex to ShEx 2.2

## participants
* [Iovka Boneva](https://github.com/iovka)
* [Claude Nanjo](https://github.com/cnanjo)
* [Eric Prud'hommeaux](https://github.com/ericprud)

## branches
* dev branch: [refactor-ast](https://github.com/fhircat/jena/tree/refactor-ast). This was the 1st step and we never renamed
* [main](https://github.com/fhircat/jena/tree/main) is kept in synch with [upstream](https://github.com/apache/jena) main
* [refactr-ast_ShExMap-manifest](https://github.com/fhircat/jena/tree/refactor-ast_ShExMap-manifest): start on ShExMap implemebntation.
  * add [ShExPathCalculator](https://github.com/apache/jena/compare/main...fhircat:jena:ShExMap-manifest?expand=1#diff-74dbb2c1f1d7f69cda1d4a3a3b64eb298bfcf7ede6650a47268e3377f31d9598)
  * test with io.shex.jena.shexmap.manifest.ShExMapManifestTest
* [refactor-ast_SemActs](https://github.com/fhircat/jena/tree/refactor-ast_SemActs): passes semActs list to ShapeExpr; prettier ShexParseException in Shex
* [add-base-to-PrefixMapping](https://github.com/fhircat/jena/tree/add-base-to-PrefixMapping): add BASE to PrefixMapping for use in QueryShapeMap (it already has the prefixes)
* [add-base-to-PrefixMapping-and-PrefixMap](https://github.com/fhircat/jena/tree/add-base-to-PrefixMapping-and-PrefixMap): add BASE to PrefixMapping and its less fancy cousin PrefixMap

## visitors
ShEx visitors are split across three interfaces to cover ShapeExprs, TripleExprs, and NodeConstraints. The `Void*` interfaces (e.g.  `VoidShapeExprVisitor`) are inspired by the [javaparser Void* visitors](https://github.com/javaparser/javaparser/tree/master/javaparser-core/src/main/java/com/github/javaparser/ast/visitor). We intend to create `Modifier*` visitors as well. 

## additional tests
EXTENDS functionality is tested with 17 added schemas: 0Extends1.shex, 1dot3ExtendsLN.shex, 1dot3Extends.shex, 1dotAbstractShapeCode1.shex, 1dotAbstract.shex, 1dotExtends1.shex, AND3G.shex, ANDAbstract.shex, Extend3G.shex, ExtendAND3G.shex, ExtendANDExtend3GAND3G.shex, extends-abstract-multi-empty.shex, ExtendsRepeatedP.shex, Extends-sAB.shex, shapeExtern.shextern, test-manifest-to-shex-manifest.js, vitals-RESTRICTS.shex
