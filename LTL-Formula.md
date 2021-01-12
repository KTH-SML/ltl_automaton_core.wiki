# LTL formula
The package relies on [LTL2BA](http://www.lsv.fr/~gastin/ltl2ba/) to generate the Büchi automaton from the LTL formula, and therefor the syntax of the formula should relate to LTL2BA syntax for both hard and soft task:

- Propositonal Symbols:

        true, false
        any lowercase string (being transition system state)

- Boolean operators:

        !   (negation)
        ->  (implication)
        <-> (equivalence)
        &&  (and)
        ||  (or)

- Temporal operators:

        []  (always)
        <>  (eventually)
        U   (until)
        V   (release)
        X   (next)