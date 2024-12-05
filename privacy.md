Privacy
=======

Guards
------

The algorithm does not use actual data of the triplestore, rather it
takes the counts of every data element with a
<http://semanticscience.org/resource/SIO_000008> relation. For this no
privacy guards were put in place. Note however that this algorithm can
expose what columns have a low number of occurrences.

Data sharing
------------

The counts of the variables are shared with the aggregating
organisation.

Vulnerabilities to known attacks
--------------------------------

  --------------------------------------------------------------------------------
  Attack              Risk          Risk analysis
                      eliminated?   
  ------------------- ------------- ----------------------------------------------
  **Identification of t.b.d.        The algorithm will expose what column/value
  privacy-sensitive                 combinations have a low number of counts, but
  columns and                       it is not yet decided whether this is a
  values**                          feature or a \'bug\'.

  Reconstruction      not relevant  The algorithm does not use actual data of the
                                    triplestore, rather it takes the counts of
                                    every element.

  Differencing        not relevant  The algorithm does not use actual data of the
                                    triplestore, rather it takes the counts of
                                    every element.

  Deep Leakage from   not relevant  The algorithm does not use actual data of the
  Gradients (DLG)                   triplestore, rather it takes the counts of
                                    every element.

  Generative          not relevant  The algorithm does not use actual data of the
  Adversarial                       triplestore, rather it takes the counts of
  Networks (GAN)                    every element.

  Model Inversion     not relevant  The algorithm does not use actual data of the
                                    triplestore, rather it takes the counts of
                                    every element.

  Watermark Attack    not relevant  The algorithm does not use actual data of the
                                    triplestore, rather it takes the counts of
                                    every element.
  --------------------------------------------------------------------------------
