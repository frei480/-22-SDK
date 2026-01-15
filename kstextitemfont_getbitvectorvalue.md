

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


| [API интерфейсов. Версия 5](ag57940.md) > [Текстовый документ (Интерфейс ksDocumentTxt) ](ksdocumenttxt.md) > [ksDocumentTxt - методы ](ksdocumenttxt_methods.md) > [Интерфейсы параметров элементов текста ](ck1918891.md) > [Интерфейс ksTextItemFont ](kstextitemfont.md) > [ksTextItemFont - методы ](kstextitemfont_methods.md) GetBitVectorValue - Получить значение битового вектора, определяющего начертание символов | Scroll [ [ [ ](kstextitemfont_init.md "К следующему разделу")](kstextitemfont_methods.md "На уровень выше")](kstextitemfont_methods.md "К предыдущему разделу") |
| --- | --- |
  
Синтаксис Automation:

BOOL GetBitVectorValue (long bitVector);

Выходной параметр:

| bitVector | \- значение битового флага. |
| --- | --- |
  
[Признаки начертания текста...](textflags.md)

Возвращаемое значение:

| TRUE | \- если флаги "взведены", |
| --- | --- |
| FALSE | \- если флаги "сброшены". |
  
Примечание:

В отличие от GetBitVector этот метод позволяет получить значение конкретного флага.

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |