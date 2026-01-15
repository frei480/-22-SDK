

## Please enable JavaScript to view this site.

# Справочная система SDK КОМПАС-3D

  * [Поделиться](javascript:hmWebHelp.closeTopNav\(\); "Share this Topic")
  * [Сайт АСКОН](https://ascon.ru/ "Сайт АСКОН")
  * КОМПАС-3D
    * [Видео](https://kompas.ru/publications/video "Видео")
    * [Статьи](https://kompas.ru/publications/articles/ "Статьи")
  * Ресурсы
    * [Форум](https://forum.ascon.ru/ "Форум пользователей")
    * [Поддержка](https://support.ascon.ru/request/ "Служба поддержки")
    * [ВКонтакте](https://vk.com/kompas_home "КОМПАС-3D ВКонтакте")
  * 


| » Нет разделов более высокого уровня « ksCalculate, ksCalculateReset - пример использования | Scroll |
| --- | --- |
  
//очистить массив переменных

ksCalculateReset ();

char buf [128];

double resD;

//добавить переменную A1 = 100

int rezI = ksCalculate ("A1 = 100", &resD);

sprintf (buf,"resD = %f rezI = %d", resD, rezI);

Message (buf);

//добавить переменную A2 = 200

rezI = ksCalculate ("A2 = 200", &resD);

sprintf (buf,"resD = %f rezI = %d", resD, rezI);

Message (buf);

//подсчитать результат выражения

rezI = ksCalculate ("(A1 A2) * sqrt(4)", &resD);

sprintf (buf,"resD = %f rezI = %d", resD, rezI);

Message (buf);

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |