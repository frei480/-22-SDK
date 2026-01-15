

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Простановка текстовых надписей ](cm1738402.md) > [Функции работы с текстовыми надписями и таблицами ](text_labels_fncts_common.md) GetTextLengthFromReference - Получить длину текста, заданного указателем | Scroll [ [ [ ](ksconverttexttocurve.md "К следующему разделу")](text_labels_fncts_common.md "На уровень выше")](gettextlengthw.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](gettextlength_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksGetTextLengthFromReference](ksdocument2d_ksgettextlengthfromreference.md).

Синтаксис:

double GetTextLengthFromReference (reference pText);

Входной параметр:

| pText | \- указатель на текст. |
| --- | --- |
  
Возвращаемое значение:

|  | вычисленное значение длины текста (в миллиметрах). |
| --- | --- |
  
Примечание:

Функция может принимать строку в синтаксисе версии КОМПАС 4 (спецзнаки, дроби, отклонения).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |