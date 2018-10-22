* ExcludedClasses-Annotation should allow to solve Ambiguous dependencies 
* ActivatedAlternatives (or enabledAlternativeStereoTypes) should prevent the validation of the replaced beans
    * to prevent ambiguous dependencies
    * to avoid the necessity to handle further dependencies exclusively connected with the replaced beans. Like further injects, further necessary classpaths, ... 
* @Mock should also work effectivly in "helping" Testbeans.