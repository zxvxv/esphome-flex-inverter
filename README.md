Cieszę się, że Ci się podoba! Zgodnie z umową, oto gotowa wersja po angielsku do wklejenia w plik README:

About the Project
This project is a complete implementation that includes almost all entities, based on the documentation provided directly to us by the exclusive importer.

Important Note Regarding the BMS:
The inverter does not expose voltage, current, and power readings directly from the BMS to the Modbus. The addresses assigned to these parameters return duplicated readings from the inverter's own registers. Aside from this one exception, the entire communication works perfectly.

Hardware Information (Waveshare Boards)
The implementation was designed and tested based on Waveshare ESP boards. To fully utilize the capabilities of this project, you should pay attention to choosing the right version:

Waveshare SKU 35152 (Recommended): Features a built-in relay, with which our custom automation (described below) is integrated. We highly recommend this variant, even if only to be able to automatically control additional cooling fans for the inverter.

Waveshare SKU 32154 (Cheaper Alternative): This version does not have an integrated relay. Instead, it has a built-in CAN interface, which is completely useless for this project. If you choose this board, the relay automation described below will not work (due to the lack of a physical component).

Note: If you are using other ESP boards, you must manually adjust the RX and TX pin assignments in the code according to your specific hardware specifications.

Built-in Relay Automation (only for SKU 35152)
Our implementation includes an advanced, fully autonomous control module for the built-in relay (assigned to the GPIO47 pin). The entire logic is executed locally on the ESP microcontroller every 5 seconds, which guarantees 100% reliability and operation even in the event of a WiFi connection loss or a Home Assistant server failure.

From the user interface, you can change the hysteresis parameters (turn-on and turn-off thresholds) on the fly and select one of 5 operating modes:

Mode: Off (Hard OFF)
Complete sleep of the automation and forced turn-off of the relay.

Mode: Manual
Allows for traditional, manual control of the relay directly from the user interface.

Mode: Grid Overvoltage (Self-consumption at high voltage)
The system continuously monitors the voltage on all three phases. If the voltage on any of them exceeds the set threshold (e.g., 251V), the relay turns on.
Application: Automatically turning on a water heater boiler to "drop" the grid voltage and prevent the inverter from shutting down due to an overvoltage error.

Mode: Battery Excess (Energy Dump)
Control based on the State of Charge (SOC) of the energy storage.
Application: When the batteries are full (e.g., >98%), the system automatically starts an external load (e.g., a heat pump or water heater) and turns it off when the SOC drops to a set level (e.g., 90%). This allows you to maximize the consumption of free solar energy instead of exporting it to the grid.

Mode: Inverter Cooling
Automation based on reading the temperature of the inverter's AC section.
Application: Controlling additional fans cooling the inverter's heatsink. This prevents the equipment from overheating under heavy load (thermal throttling). The fans will turn on after exceeding, for example, 44°C and turn off when the inverter cools down to 41°C.

====================================================

O projekcie
Niniejszy projekt to kompletne wdrożenie, które zawiera niemal wszystkie encje w oparciu o dokumentację udostępnioną nam bezpośrednio przez wyłącznego importera.

Ważne zastrzeżenie dotyczące BMS:
Inwerter nie wystawia do magistrali Modbus odczytów napięcia, prądu oraz mocy bezpośrednio z BMS. Pod adresami przypisanymi do tych parametrów znajdują się zdublowane odczyty z rejestrów samego inwertera. Poza tym jednym wyjątkiem, cała komunikacja działa poprawnie.

Informacje sprzętowe (Płytki Waveshare)
Wdrożenie było projektowane i testowane w oparciu o układy ESP firmy Waveshare. Aby w pełni wykorzystać możliwości projektu, powinieneś zwrócić uwagę na wybór odpowiedniej wersji:

Waveshare SKU 35152 (Rekomendowana): Posiada wbudowany stycznik (przekaźnik), z którym zintegrowana jest nasza autorska automatyka (opisana poniżej). Gorąco polecamy ten wariant chociażby po to, aby móc automatycznie sterować dodatkowymi wentylatorami chłodzącymi inwerter.

Waveshare SKU 32154 (Tańsza alternatywa): Ta wersja nie posiada zintegrowanego stycznika. W jego miejsce wbudowano interfejs CAN, który w przypadku tego projektu jest całkowicie bezużyteczny. Decydując się na ten układ, opisana poniżej automatyka przekaźnika nie będzie działać (brak fizycznego komponentu).

Uwaga: W przypadku korzystania z innych płytek ESP, należy samodzielnie dostosować w kodzie przypisanie pinów RX oraz TX stosownie do własnego sprzętu.

Wbudowana Automatyka Stycznika (tylko dla SKU 35152)
Nasze wdrożenie zawiera zaawansowany, w pełni autonomiczny moduł sterowania wbudowanym stycznikiem (przypisanym do pinu GPIO47). Cała logika wykonywana jest lokalnie na mikrokontrolerze ESP co 5 sekund, co gwarantuje 100% niezawodność i działanie nawet w przypadku utraty połączenia WiFi czy awarii serwera Home Assistant.

Z poziomu interfejsu możesz w locie zmieniać parametry histerezy (progi załączenia i wyłączenia) oraz wybrać jeden z 5 trybów pracy:

Tryb: Wyłączony (Twardy OFF)
Całkowite uśpienie automatyki i wymuszenie wyłączenia stycznika.

Tryb: Ręczny
Pozwala na tradycyjne, ręczne sterowanie stycznikiem z poziomu interfejsu użytkownika.

Tryb: Przepięcie Sieci (Autokonsumpcja przy wysokim napięciu)
System na bieżąco monitoruje napięcie na wszystkich trzech fazach. Jeśli na którejkolwiek z nich napięcie przekroczy ustawiony próg (np. 251V), stycznik się załącza.
Zastosowanie: Automatyczne odpalanie grzałki w bojlerze, aby "zbić" napięcie w sieci i zapobiec wyłączeniu się inwertera.

Tryb: Nadmiar Baterii (Zrzut energii)
Sterowanie oparte o stan naładowania (SOC) magazynu energii.
Zastosowanie: Gdy akumulatory są pełne (np. >98%), system automatycznie uruchamia zewnętrzne obciążenie (np. pompę ciepła lub grzałkę) i wyłącza je, gdy SOC spadnie do ustalonego poziomu (np. 90%). Pozwala to maksymalnie skonsumować darmową energię ze słońca, zamiast oddawać ją do sieci.

Tryb: Chłodzenie Inwertera
Automatyka oparta o odczyt temperatury sekcji AC inwertera.
Zastosowanie: Sterowanie dodatkowymi wentylatorami chłodzącymi radiator falownika. Zapobiega to przegrzewaniu się sprzętu pod dużym obciążeniem. Wentylatory włączą się po przekroczeniu np. 44°C i wyłączą, gdy falownik ostygnie do 41°C.
