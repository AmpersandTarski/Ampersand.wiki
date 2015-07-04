Purpose for this page
=====================

This page corresponds to issue 113 https://github.com/AmpersandTarski/ampersand/issues/133
This page is created to discuss what the new synax should look like.
It should develop into a documentation page for the new syntax.

Purpose of the new syntax
-------------------------
We do not aim to replace all of Ampersand's syntax, just the part intended for user interfaces.
So RULE, CONCEPT, and RELATION are out of scope for this discussion.
VIOLATION, INTERFACE and VIEW are in scope.
These are constructs that can be described in a BOX-like way.

The new syntax should support several templating mechanisms, in order to allow HTML template generation, PHP generation, and even EXEC-ENGINE generation.

Consensus
=========
An interface corresponds to a context. (The context that is currently in scope, or most recently mentioned.)
An example syntax for INTERFACE:

    INTERFACE TO HTML
      "Main" <Zwolle for="Manager" whenMissing="Sorry, u bent geen manager"> : V[SESSION];role;'Manager';V[Roles*A]
        { "atom"   : I
        , : "Vul uw naam in"
        , <Empty size="3px">
        , "postcode" : adres
            REF "PostcodeFinder"
        }

Parser for INTERFACE (pseudocode):

    > interface = Interface <$> Key "INTERFACE"
    >                       <*> optional defaultInterfaceType (Key "TO" *> interfaceType)
    >                       <*> interfaceBranch
    > interfaceType = Key "HTML" <|> Key "JAVA"
    > interfaceBranch = BranchTriple <$> option identifier
    >                                <*> option htmlLikeThing -- creates a "Maybe HtmlLikeThing"
    >                                <*> option (Key ":" *> expression)
    >                                <*> option (   (Key "{" *> interfaceList <* Key "}")
    >                                           <|> (Key "REF" *> (Right <$> identifier))
    >                                           )
    > htmlLikeThing = TAG <$> (Key "<" *> identifier) <*> (repeat keyValuePair))
    > interfaceList = Left <$> repeatWithSeperator (Key ",") interfaceBranch
                          

Discussion
==========

sjcjoosten: should we also discuss the Haskell data-type here? This can help understand the difficulties in implementation.

sjcjoosten: I think the current consensus for Interface is great! (I put it there)