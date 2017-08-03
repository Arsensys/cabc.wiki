CABC is a simple cipher algorithm. It implements the [Substitution](https://en.wikipedia.org/wiki/Substitution_cipher) principles by using arrays of characters. Suffling the arrays will cause the algorithm to generate diferents hashes.

# How to Use

For generate the hash for a String just create an instance of  **CabcAlgorithm** class, then pass the String parameter to wrapper method. Example

``CabcAlgorithm ca = new CabcAlgorithm();``

``System.out.println(ca.wrapper("Sandwich."));``  