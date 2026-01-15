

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Простановка текстовых надписей ](cm1738402.md) > [Функции работы с текстовыми надписями и таблицами ](text_labels_fncts_common.md) GetTextLength - Получить длину текста | Scroll [ [ [ ](gettextlengthw.md "К следующему разделу")](text_labels_fncts_common.md "На уровень выше")](text_labels_fncts_common.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](gettextlength_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksGetTextLength](ksdocument2d_ksgettextlength.md).

Синтаксис:

double GetTextLength (char * text, unsigned short style);

Входные параметры:

| style | \- стиль текста. |
| --- | --- |
  
[Системные стили текстов...](tstyles.md)

Входные параметры:

| text | \- указатель на строку текста. |
| --- | --- |
  
Возвращаемое значение:

|  | вычисленное значение длины текста (в миллиметрах). |
| --- | --- |
  
Примечание:

1\. Функция может принимать строку в синтаксисе версии КОМПАС 4 (спецзнаки, дроби, отклонения).

2\. При использовании Unicode следует использовать функцию [GetTextLengthW](gettextlengthw.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |