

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


| » Нет разделов более высокого уровня « ksGetQualityDefects - Пример использования | Scroll |
| --- | --- |
  
double high = 0, low = 0; // отклонения

char name[20]; // поле допуска

::strcpy(name, "H7"); // умолчательное значение

if (ReadString("Укажите поле допуска", name, 4)) { // запрос поля допуска у пользователя

double dimValue = 15; // значение размера в мм

if (ReadDouble("Введите размер в мм:", 15, 0, 500, &dimValue)) { // запрос значения размера у пользователя

::ksGetQualityDefects(name, dimValue, &high, &low, true/*inMM*/); // получить отклонения в мм

char buf[255]; // строка сообщения

::sprintf(buf, "Поле допуска %s\nЗначение = %g, high = %g, low = %g",

name, dimValue, high, low); // формируем сообщение

::Message(buf); // выводим сообщение

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |