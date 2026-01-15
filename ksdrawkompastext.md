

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


| [API экспортных функций](export_function.md) > [Функции работы с прикладной библиотекой ](cn1731963.md) > [Функции вывода на экран ](screen_output_fncts_common.md) ksDrawKompasText - Отрисовать текст в формате КОМПАС в окне | Scroll [ [ [ ](ksdrawkompastextw.md "К следующему разделу")](screen_output_fncts_common.md "На уровень выше")](ksdrawkompasgroup.md "К предыдущему разделу") |
| --- | --- |
  
Аналог данной функции при использовании Automation - метод [KompasObject::ksDrawKompasText](kompasobject_ksdrawkompastext.md).

Синтаксис:

int LIB_FUNC ksDrawKompasText( void *HWindow, LPSTR text );

Входной параметр:

| HWindow | \- дескриптор окна для отрисовки слайда, |
| --- | --- |
| text | \- текст. |
  
Примечание.

При использовании Unicode следует использовать функцию [ksDrawKompasTextW](ksdrawkompastextw.md).

Подразделы:

(отсутствуют)

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |