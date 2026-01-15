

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


| [API интерфейсов. Версия 5](ag57940.md) > [Графический документ (Интерфейсы - ksDocument2D и IDocument2D) ](ksdocument2d.md) > [ksDocument2D - методы ](ksdocument2d_methods.md) > [Текстовые надписи ](bt1731191.md) ksSetTextLineAlign - Установить выравнивание текста | Scroll [ [ [ ](ksdocument2d_kssettablecolumntext.md "К следующему разделу")](bt1731191.md "На уровень выше")](ksdocument2d_kssettextalign.md "К предыдущему разделу") |
| --- | --- |
  
[Интерфейс...](ksdocument2d.md)

Аналог данного метода при использовании API экспортных функций - [ksSetTextLineAlign](kssettextlinealign.md).

Синтаксис Automation:

int ksSetTextLineAlign (short align);

Входной параметр:

| align | \- признак выравнивания: 0 - по левому краю, 1 - по центру, 2 - по правому краю, 3 - по ширине. |
| --- | --- |
  
Возвращаемое значение:

| предыдущий признак выравнивания | \- в случае успешного завершения, |
| --- | --- |
| -1 | \- в случае неудачи. |
  
Примечание.

Функция [ksDocument2D::ksSetTextLineAlign](ksdocument2d_kssettextlinealign.md) должна использоваться внутри блока, т.е. необходимо, чтобы был открытый на редактирование текст. Иначе функция не работает.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |