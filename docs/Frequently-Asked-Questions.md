# Frequently Asked Questions

This section provides answers to common questions about using BC Gov Common Notify, including templates, notifications, SMS and email delivery.

## SMS

??? question "How is the SMS character count calculated?"

    The character count shown when creating an SMS template is an estimate, not an exact count.

    The estimate does not include the values of template variables. The final character count may vary depending on the actual values inserted when the notification is sent.

    # SMS Character Count and Message Parts

    ## Overview

    The number of characters supported in an SMS message depends on the characters used in the message.

    A single SMS message can contain up to 140 bytes of information. The character limit depends on whether the message uses only characters from the GSM 03.38 character set or includes characters outside that set.

    ## SMS Character Limits

    | Character Set | Single Message Limit | Multipart Message Limit |
    |---|---:|---:|
    | GSM 03.38 (GSM 7-bit) | 160 characters | 153 characters per part |
    | Non-GSM 03.38 characters | 70 characters | 67 characters per part |

    When a message exceeds the single-message limit, it is divided into multiple parts. Additional information is included with each part so the recipient's device can display the message in the correct order.

    The maximum supported message size is:
    - **1,530 GSM characters**
    - **630 non-GSM characters**

    Messages exceeding these limits may fail.

    ## GSM 03.38 Character Set

    The following table lists the standard characters included in the GSM 03.38 character set. Messages containing only these characters can contain up to 160 characters in a single SMS message.

    | Character Set | Characters |
    |---|---|
    | Uppercase letters | A B C D E F G H I J K L M |
    | Uppercase letters | N O P Q R S T U V W X Y Z |
    | Lowercase letters | a b c d e f g h i j k l m |
    | Lowercase letters | n o p q r s t u v w x y z |
    | Accented letters | à Å å Ä ä Ç É é è ì Ñ ñ ò |
    | Accented letters | Ø ø Ö ö ù Ü ü Æ æ ß |
    | Numbers | 0 1 2 3 4 5 6 7 8 9 |
    | Symbols | & * @ : , ¤ $ = ! > # - ¡ ¿ ( < % . + |
    | Symbols | £ ? " ) § ; ' / _ ¥ |
    | Greek letters | Δ Φ Γ Λ Ω Π Ψ Σ Θ Ξ |

    ### Additional GSM Characters

    The GSM 03.38 character set also includes the following characters. Each counts as **two characters** because it includes an invisible escape character.

    | Characters |
    |---|
    | ^ |
    | { |
    | } |
    | \ |
    | [ |
    | ] |
    | ~ |
    | \| |
    | € |

    The character set also includes a space, line feed, carriage return and escape control characters.

    ## Characters Outside the GSM 03.38 Set

    If a message contains even one character outside the GSM 03.38 character set, the message uses a different encoding.

    Examples include:
    - Curly quotation marks, such as `’` and `“`
    - Many characters from non-Latin writing systems
    - Certain special symbols and emojis

    For messages using non-GSM characters, the limit is 70 characters for a single message or 67 characters per part for a multipart message.

    For example, a message containing a curly apostrophe (`’`) instead of a standard apostrophe (`'`) may use non-GSM encoding, even if all other characters are standard GSM characters.

    ## Message Parts

    When a message exceeds the single-message character limit, it is divided into multiple parts.

    | Encoding | Characters per Single Message | Characters per Multipart Part |
    |---|---:|---:|
    | GSM 03.38 | 160 | 153 |
    | Non-GSM 03.38 | 70 | 67 |

    Each multipart segment includes additional information that allows the recipient's device to reassemble the message in the correct order.

    Messages containing multiple parts are charged according to the number of message parts sent.