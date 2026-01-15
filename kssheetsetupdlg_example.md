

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


| » Нет разделов более высокого уровня « ksSheetSetupDlg - пример использования | Scroll |
| --- | --- |
  
DocumentParam par;

par.type = lt_DocSheetStandart;

par.sheet.stPar.format = 4;

par.sheet.stPar.multiply = 1;

par.sheet.stPar.direct = 0;

if ( ::ksSheetSetupDlg(&par, ::GetHWindow()) ) {

char buf[256];

if ( par.type == lt_DocSheetStandart ) {

::sprintf( buf, "Стандартный лист : формат A%d, кратность %d, расположение %s", par.sheet.stPar.format,

par.sheet.stPar.multiply, par.sheet.stPar.direct ? "горизонтально" : "вертикально" );

}

else {

::sprintf( buf, "Пользовательский формат : Длина %g, Высота %g", par.sheet.usPar.width,

par.sheet.usPar.height );

}

::Message( buf );

}

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |