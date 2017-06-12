Wyskakujące okna z komunikatem (*alert*) lub z prośbą o potwierdzenie (*confirm*) można zrealizować na kilka sposobów.
Nie każdy ze sposobów spełnia dane wymagania.

Biblioteka **Bootstrap** posiada "wbudowany" mechanizm **modal**, ale mechanizm ten dostępny jest z poziomu szablonu html, zaś potrzebowałem zastąpić polecenia **alert** i **confirm** wywoływane z poziomu kodu TS.

Poniżej podano wady i zalety kilku rozwiązań znalezionych w Internecie (większość opartych jest o bibliotekę Bootstrap), które zostały stwierdzone w czasie weryfikacji :

- **ngx-bootstrap**

nie udało się znaleźć rozwiązania, które pozwoliłoby wywołać okno alert z poziomu kodu TS;

bez problemu działa, gdy wywoływanie kodu okna alert/confirm jest z poziomu szablonu html;

https://www.npmjs.com/package/ngx-bootstrap

- **ngui-popup**

umożliwia wywoływanie okna alert i confirm z poziomu kodu TS;

nie można zmienić opisu przycisków; 

nie jest zgodny ze stylem Bootstrap, głównie wygląd przycisków;

https://www.npmjs.com/package/@ngui/popup

- **angular2-modal**

umożliwia wywoływanie okna alert i confirm z poziomu kodu TS;

jest zgodny ze stylem Bootstrap;

https://www.npmjs.com/package/angular2-modal

problem poprawnej współpracy z Bootstrap w wer. 4.0.0.alfa-6 (choć okno się tworzy, to nie jest wyświetlane) - są dostępne rozwiązania, ale u mnie nie zadziałały;

https://github.com/shlomiassaf/angular2-modal/issues/280

- **ngx-bootstrap-modal**

umożliwia wywoływanie okna alert i confirm z poziomu kodu TS;

jest zgodny ze stylem Bootstrap;

rozwiązanie to oferuje dodatkowo okna typu **ParentDialog** i **Prompt**, które nie zostały wykorzystane w większym projekcie.

Jedyna wada, że część opisu/komunikatów jest po chińsku

https://www.npmjs.com/package/ngx-bootstrap-modal

https://cipchk.github.io/ngx-bootstrap-modal/
