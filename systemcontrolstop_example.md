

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


| » Нет разделов более высокого уровня « SystemControlStop - Пример использования | Scroll |
| --- | --- |
  
class TEskWin : public TDialog

{

public:

TEskWin(TWindow *parent);

protected:

void EvDialogCommand1();

void EvClose();

DECLARE_RESPONSE_TABLE(TEskWin);

void TEskWin::EvClose() {

TDialog::EvClose();

SystemControlStop();

}

//точка входа в библиотеку

extern "C" void far __export pascal LibraryEntry (unsigned int)

{

TWindow *parent = GetWindowPtr((HWND)GetHWindow());

if (parent)

{

TEskWin *eskw = new TEskWin(parent);

eskw->Create(); //немодальный диалог

SystemControlStart("Остановить ESK");

//в это место библиотеки вернемся только после выполнения SystemControlStop();

delete eskw;

}

};

© ООО «АСКОН-Системы проектирования», 2024. Все права защищены. | Единая телефонная линия: 8-800-700-00-78

  * СодержаниеСодержане
  * Указатель
  * Поиск



|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |