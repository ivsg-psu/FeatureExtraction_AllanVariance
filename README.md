# Allan Variance

<p align="center">
  <img src="https://github.com/ivsg-psu/FeatureExtraction_AllanVariance_FAVAR/blob/main/Images/favar_algorithm.svg?raw=true" alt="FAVAR algorithm: each level averages pairs of values from the level above" width="800">
</p>

***
Welcome to the group's repo hub for codes that use the Allan variance (AVAR). Specifically, this page links out to the repos that compute the Allan variance, that make it fast for large data sets, and that use it to study filters and controllers.

The Allan variance shows how much the average of a signal changes from one stretch of time to the next, for short stretches and for long ones. White noise averages out, so its Allan variance falls as the stretches get longer. A random walk drifts, so its Allan variance rises. When a signal holds both, the lowest point of the curve marks the length of time at which averaging works best.

Note that this repo does NOT include code. It is one part of the group's [Feature Extraction](https://github.com/ivsg-psu/FeatureExtraction) codes, under "Noise Features". To start, pick a repo below, clone it, and run the main demo script in its root folder (its name starts with `script_demo_`): it installs what the repo needs.

<!-- TABLE OF CONTENTS -->
## Table of Contents

<details open>
  <summary> Click to see/unsee </summary>

  <ol>
    <li>
      <a href="#core-library">Core Library</a>
      The functions that the other repos use: Allan variance, noise coefficients, noise synthesis, and confidence bounds.
    </li>
    <li>
      <a href="#fast-algorithms">Fast Algorithms</a>
      These are codes that compute the Allan variance of long data sets quickly, or from data as a database stores it.
    </li>
    <li>
      <a href="#filters">Filters</a>
      These are codes that use the Allan variance to judge digital filters: how long a window, or how high an order, is best.
    </li>
    <li>
      <a href="#controllers">Controllers</a>
      These are codes that use the Allan variance to compare controllers whose measurements hold noise and drift.
    </li>
    <li>
      <a href="#further-reading">Further Reading</a>
      Articles behind the codes.
    </li>
  </ol>
</details>

<a href="#allan-variance">Back to top</a>

***

## Core Library

<!-- CORE LIBRARY -->
<details open>
  <summary> Click to see/unsee </summary>
  <ul>
    <li>
      <a href="https://github.com/ivsg-psu/FeatureExtraction_AllanVariance_AllanVarianceClassLibrary">
      FeatureExtraction_AllanVariance_AllanVarianceClassLibrary
      </a>
      <br>
      This is the core library to perform Allan variance noise analysis, and the home of the functions the other repos share. It estimates the Allan variance of regularly and irregularly sampled data, finds noise coefficients from it, predicts it from those coefficients, synthesizes noise, and gives confidence bounds.
    </li>
  </ul>
</details>

<a href="#allan-variance">Back to top</a>

***

## Fast Algorithms

<!-- FAST ALGORITHMS -->
<details open>
  <summary> Click to see/unsee </summary>
  <ul>
    <li>
      <a href="https://github.com/ivsg-psu/FeatureExtraction_AllanVariance_FAVAR">
      FeatureExtraction_AllanVariance_FAVAR
      </a>
      <br>
      This is the code for the FAVAR ("Fast Allan Variance") algorithm. It computes the Allan variance much faster than the ordinary method, with the same result. It also handles data sampled at irregular times, and data that arrives one sample at a time.
    </li>
    <li>
      <a href="https://github.com/ivsg-psu/FeatureExtraction_AllanVariance_BplusTreeDatabaseImplementation">
      FeatureExtraction_AllanVariance_B<sup>+</sup>treeDatabaseImplementation
      </a>
      <br>
      This code estimates the Allan variance from the way a signal is stored in a B<sup>+</sup> tree, the kind of sorted tree that databases use to index their data. One tree gives one estimate per level.
    </li>
  </ul>
</details>

<a href="#allan-variance">Back to top</a>

***

## Filters

<!-- FILTERS -->
<details open>
  <summary> Click to see/unsee </summary>
  <ul>
    <li>
      <a href="https://github.com/ivsg-psu/FeatureExtraction_AllanVariance_MAfilter">
      FeatureExtraction_AllanVariance_MAfilter
      </a>
      <br>
      This is the code for the Allan variance analysis of the moving average (MA) filter. It asks how long the filter's window should be when a signal contains both white noise and random walk.
    </li>
    <li>
      <a href="https://github.com/ivsg-psu/FeatureExtraction_AllanVariance_FIRandIIRfilters">
      FeatureExtraction_AllanVariance_FIRandIIRfilters
      </a>
      <br>
      This is the code for the Allan variance analysis of FIR and IIR filters. It shows how the order and the cutoff frequency change the noise that is left in a signal, and how to pick an FIR filter that behaves like a given IIR filter.
    </li>
  </ul>
</details>

<a href="#allan-variance">Back to top</a>

***

## Controllers

<!-- CONTROLLERS -->
<details open>
  <summary> Click to see/unsee </summary>
  <ul>
    <li>
      <a href="https://github.com/ivsg-psu/FeatureExtraction_AllanVariance_AnalysisOfPID">
      FeatureExtraction_AllanVariance_AnalysisOfPID
      </a>
      <br>
      This is the code for the Allan variance analysis of P, PI and windowed PI controllers with noise on the measurement. It looks at how the length of the integral's window changes the error.
    </li>
    <li>
      <a href="https://github.com/ivsg-psu/https-github.com-ivsg-psu-FeatureExtraction_AllanVariance_AnalysisOfILC">
      FeatureExtraction_AllanVariance_AnalysisOfILC
      </a>
      <br>
      This is the code for the Allan variance analysis of iterative learning control (ILC), where a controller repeats a task and learns from its last error. It studies when that learning should be reset.
    </li>
  </ul>
</details>

<a href="#allan-variance">Back to top</a>

***

## Further Reading

The repos above cite these articles:

### Allan variance of irregularly sampled data

See: [the article that the function `fcn_AVAR_avarI` follows](https://ieeexplore.ieee.org/abstract/document/9268459)

### Iterative learning control

See: "Iterative Learning Control: A Tutorial and Big Picture View" by Moore, Chen and Ahn, 45th IEEE Conference on Decision and Control, 2006

<a href="#allan-variance">Back to top</a>
