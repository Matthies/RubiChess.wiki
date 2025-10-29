
_What is the name of your engine, do you use a github repository?_
* RubiChess can be found at https://github.com/Matthies/RubiChess

_Who is the main author of your engine’s code?_
* Me (Andreas Matthies)

_Which are your usernames (handles) in TCEC Discord and Twitch chat?_
* Discord: rubi6985 (Display: Rubi)
* Twitch: rubichess (Display: RubiChess)

_Do you prefer being identified as author by your real name or by a pseudonym?_
* I don't care.

_Does your engine contain AI generated code, if so which part(s), and when was this genererated by which AI(s)?_
* No

_What is the license(s) under which (if applicable: the various parts of) your engine’s code is/are placed?_
* GPLv3

_Please name the parts and the authors of the code you use for training in case you use a neural network?_
* I'm using an old (forked Mar 5, 2023) and slightly modified version of the nnue-pytorch trainer of Stockfish.

_In case your engine uses Training Data (NNUE or NN parts): what is the origin of this data? Did you obtain permission for use from the original authors if applicable?_
* I'm using training data created by RubiChess on a single server (old and slow but running almost 24/7). Version is switched to current one every 2-3 months and sometimes parameters for generating the data change.
    
_Please name any other engines and authors whose code (if applicable: the various parts of) your engine uses, including any NNUE/NN code if applicable?_
* I have looked at almost every open source engine and took a lot of code from them since I started in 2016. Some are mentioned in source code, some are mentioned in commit messages, some are mentioned on Github site. If someone cares about details, he may ask for details but I doubt that I will spend more time on this.

_Does you engine comply with the unofficial [TCEC NNUE Guideline](https://wiki.chessdom.org/TCEC_NNUE_Guideline), to the best of your knowledge? If so please tell us why you believe it does?_
* I think so. NNUE architecture is old version of Stockfish. Training data is original.

_Describe the unique features of your engine, what is with it that no other engines do, or how no other engines work, or was invented for it before others employed a similar thing too?_
* RubiChess tries to be a rock-solid engine with a good user/GUI-interface e.g. measuring GUI delay to avoid time forfeits, displaying long PV, avoiding spending much time when mate is found, avoiding stupid sacrifices suggested by TB DTZ and has some internal and maybe unique features like debugging search but it is probably a quite boring engine.

_What is your engine's approximate elo?_
* Depends where your Elo anchor is. Just look at CCRL then you get an idea of Elo of all engines. Stupid question in my opinion.

_Do you allow TCEC to publish your replies to this questionnaire (please also indicate here if you want your real name anonymized, see question 4)?_
* I dont care.

_Is there any other information you think is relevant and is missing from your replies above?_
* This questionnaire is quite annoying. Nothing really changed since my engine started playing at TCEC.
