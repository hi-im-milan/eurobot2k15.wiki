#Boost biblioteka
Potrebno je skinuti boost biblioteku i smestiti je u /lib/boost folder.
Najjednostavniji način je da se biblioteka skine sa http://www.boost.org/users/history/version_1_57_0.html i raspakuje u /lib/boost i izbilduje sledećim komandama:

    ./bootstrap.sh --with libraries=chrono,filesystem,locale,serialization,signals,timer,thread,system,regex
    ./b2
Kada se proces završi proveriti da li se izgenerisane biblioteke nalaze u /libs/boost/stage/lib.

Ovo je PC bild za boost i nema prevelike važnosti za ovaj projekat. Pogledati kako se bilduje za ARM.