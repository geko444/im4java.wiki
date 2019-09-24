## 1. General Questions # {#general}

### 1.1. What exactly do you mean with JNI-hazard? ## {#jni}

Running native code using JNI from within java always imposes additional risks. The JVM is no longer sandboxed, so there might be some security issues. In addition, there could be errors like memory leaks or memory corruption within the JNI-layer (JMagick) or within the native code (ImageMagick).

This is especially dangerous for long running processes (typically web-application-servers). Memory corruption or a segmentation fault (maybe triggered by a intentionally manipulated image) might bring down the whole server.

On the other side, in reality the situation is not as bad as it sounds above. JMagick is well tested, and for standard use-cases it prooves to be very stable.

Some additional information is available on the JMagick-users mailing list where [this topic](https://sourceforge.net/mailarchive/message.php?msg_name=20cf28cd1002231148s33c99843q875f59906dd32b8b%40mail.gmail.com) has been discussed to some detail.

### 1.2. The library does not use ImageMagicks convert command, but the one supplied by Microsoft. What can I do? ## {#winconvert}

Read the Developer's Guide, section [Setting up the Environment](dev-guide.html#environment) .

### 1.3. The program xxx supports option -foo, but im4java does not. Why? And what can I do about it? ## {#cmdoption}

Keeping up with actively devolped tools is not easy, im4java will always lag behind in the support of new commandline options. But adding support for a new option is straightforward:


1. Download the source-distribution of im4java.

1. Edit the file `input/XXXinterface.txt` and add your new option. The syntax of the file should be clear.

1. Run `make src jar` . That's it!

1. Post the diff of `input/XXXinterface.txt` on the jmagick-users mailing-list. I will add it to the next version of im4java.

### 1.4. Running my code just throws a CommandException. What can I do? ## {#exception}

In case there is a CommandException, you should always print the associated error-text:

	  try {
            ...
          } catch (CommandException ce) {
            ce.printStackTrace();
            ArrayList<String> cmdError = ce.getErrorText();
            for (String line:cmdError) {
              System.err.println(line);
            }
          } catch (Exception e) {
            e.printStackTrace();
          }
	
The error-text ist the stderr of the used command. Hopefully it tells you why it failed.

## 2. Implementation related # {#implementation}

### 2.1. To be asked. ## {#meta}

To be answered.
