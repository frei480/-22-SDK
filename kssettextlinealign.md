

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


| [API экспортных функций](export_function.md) > [Функции работы с графическим документом ](cm1726661.md) > [Простановка текстовых надписей ](cm1738402.md) > [Функции работы с текстовыми надписями и таблицами ](text_labels_fncts_common.md) ksSetTextLineAlign - Установить выравнивание текста | Scroll [ [ [ ](paragraph.md "К следующему разделу")](text_labels_fncts_common.md "На уровень выше")](kssettextalign.md "К предыдущему разделу") |
| --- | --- |
  
[Пример...](kssettextlinealign_example.md)

Аналог данной функции при использовании Automation - метод [ksDocument2D::ksSetTextLineAlign](ksdocument2d_kssettextlinealign.md).

Синтаксис:

int ksSetTextLineAlign (unsigned char align);

Входной параметр:

| align | \- признак выравнивания: 0 - по левому краю, 1 - по центру, 2 - по правому краю, 3 - по ширине. |
| --- | --- |
  
Возвращаемое значение:

| предыдущий признак выравнивания | \- в случае успешного завершения, |
| --- | --- |
| -1 | \- в случае неудачи. |
  
Примечание.

Функция ksSetTextLineAlign должна использоваться внутри блока, т.е. необходимо, чтобы был открытый на редактирование текст. Иначе функция не работает.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |