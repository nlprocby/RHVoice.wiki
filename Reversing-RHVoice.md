Reversing the software is the process of understandin how it
works. Often with the goal to modify or fix it. Reversing is
a process that is usually applied to compiled programs, so
things should be easy if you have source code, but it is not
always the case. Especially if source language is unfamiliar.


### RHVoice

I needed an easy tool to speak text to me and from what I've
heard, RHVoice is the best synthesizer for Russian language.
It is made by Olga Yakovleva for people with impaired vision.
There are governmental scientific programs that are assumed
to help, but they fail for many reasons, some of them is the
lack of motivation and public feedback, because there are no
people who need voice synthesizers for life working in the
Academy of Sciences. From from my Russian friends who uses
screen reader daily, I've heard that RHVoice is the best
practical solution.

I decided to hack on RHVoice, because I wanted better human
to machine interfaces (human augmentation is one of my part
time obsessions), and also, because I see that this project
is already useful, so if I can improve its usability further,
that would be a good thing.

I also wanted to bring Belarussian language there and
understand how the whole system works.


### Reversing RHVoice for better usage experience

RHVoice is written in C++, and I have problems with that
kanguage. There is also a Python interface for RHVoice that
is required to make synthesizer usable in NVDA, so I started
my quest by reversing the NVDA plugin to get a standalone
speaking module out of it.

NVDA plugin is a .py file that calls RHVoice.dll using
ctypes. I could successfully load .dll and get RHVoice
version. Loading the synthesizer appeared more troublesome,
because there was no error reporting. Wrapper that exposed
functions from .dll contained a `catch all` expressions with
return of 0 for any error (RHVoice_new_tts_engine).

Finding the wrapper in `src/lib.cpp` took an hour or more,
just because I was not familiar with C++. Compiling it with
AppVeyour took another hour or two.


### Adding logging

RHVoice_new_tts_engine initialization function needs to be
passed a long structure with few callbacks and other
parameters. When engine fails to initialize, there was no
error message to get what went wrong. So I had to add
logging of exceptions to stderr, which is turned on by
calling RHVoice_set_logging(True).

After few more hours RHVoice.dll got logging. Downloading
new set of compiled files from AppVeyor and trying Python
module on it reported from RHVoice_tts_engine_struct:

    No language resources are available

I've got the same error on Linux while running the test:

    echo test|./build/linux/test/RHVoice-test

Reported here
https://github.com/Olga-Yakovleva/RHVoice/issues/14


### Finding language resources

`scons install` clearly sets them correctly, but I don't
want to install anything just yet. I just want to test that
the Python module works.

The message is defined in `engine.hpp` inside of exception
`no_languages`, which is thrown only in `engine.cpp`. The
code appeared too mysterious for me from the first try:

    engine::engine(const init_params& p):
      voice_profiles_spec("voice_profiles"),
      data_path(p.data_path),
      config_path(p.config_path),
      version(VERSION),
      languages(p.get_language_paths(),path::join(config_path,"dicts")),
      voices(p.get_voice_paths(),languages),
      prefer_primary_language("prefer_primary_language",true),
      logger(p.logger)
    {
      logger->log(tag,RHVoice_log_level_info,"creating a new engine");
      if(languages.empty())
        throw no_languages();

An hour later I could read that. The stuff that comes after
engine::engine function prototype (it is a method, actually)
and before functon body is called "member initializer list".

Starting from the bottom, `languages` is checked for
emptiness. It is initialized by the line above:

    languages(p.get_language_paths(),path::join(config_path,"dicts")),

`languages` is class member, defined in `engine.hpp` as
`language_list languages;`, and `language_list` is in turn
defined as `resource_list` and accepts `language_paths` and
`userdict_path` as its arguments.

Digging further, if config_path is not set, it defaults to
"./config" on Windows and "/etc/RHVoice" on Linux. These
settings are set in `src/core/SConstript`. There is also
DATA_PATH setting set to "./data" on Windows by default.

Looking at how RHVoice uses these directories, it expects to
find RHVoice.ini (Windows) there. I have no idea what are
"dicts" that `languages` requires for initialization. On the
other hand, `p.get_language_paths()` is rather clear - it
returns subdirs in `DATA_PATH/languages`. Then `languages`
constructor initializes each of the four hardcoded languages
- Russian, English, Esperanto, Georgian.

So, putting `data/languages/Russian` etc. into RHVoice.dll
dir solved initialization problem.

