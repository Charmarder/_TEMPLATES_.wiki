[Speed up calculation by running in parallel](https://perlmaven.com/speed-up-calculation-by-running-in-parallel)

## Perl one-liners
[The top 10 tricks of Perl one-liners](https://blogs.oracle.com/ksplice/entry/the_top_10_tricks_of)

## Extract the lines from a locked-down, compressed file
    sub read_zipped_secured_file {
        my $filename = shift;
        my @contents = ();
        if ( $filename =~ /\.gz$/ ) {
            open my $fh, "gzip -dc $filename |"
              or croak "Cannot unzip and open $filename: $!\n";
            @contents = map { chomp $_; $_; } <$fh>;
            close $fh;
        } else {

            # read-only permissions should be enough, but for extra obfuscation
            # SecRisk wants the file to be compressed as well
            abort("File $filename must be compressed with gzip");
        }
        return @contents;
    }

## Regex Golf
http://regex.alf.nu/

Classic Level:

    Warmup (207) - foo
    Anchors (208) - k$
    Ranges (202) - ^[a-f]+$
    Backrefs (201) - (...).*\1
    Abba (193) - ^(?!.*(.)(.)\2\1)
    A man, a plan (176) - ^(\w)[^p].*\1$
    Prime (286) - ^(?!(xx+)\1+$)
    Four (194) - ([aeio])(.\1){3}
    Order (198) - ^[^o].{4,5}$
    Triples (571) - ^([7438][1294]|87|[493][650]|14|06|173)|^0+(0[6390]|15|12)$
    Glob (382) - ^(?!.[a-ehs][^rals]|[hikmt][^i]|di|ra)
    Balance (424) - ^<((..){0,3}|(..){5,7}|(..){11,16}|.{36,}|.{17}<..)>$|^$
    Powers (93) - ^(?!(x(xx)+)\1*$)
    Long count (221) - ^0* .*0..1..1.. (..0){3}..1* .0*.1..1..0.. ..11.*
    Alphabetical (242) - ^.*\w+([en][en]|t|a|[st]er) \w+([rnse][ean][re]|s|t) \w+(tes|[sra][net][tre]|t|e)$|\w* \w*ar \w*r$
    Powers 2 (88) - ^((xxx)+|x)$

    You have 3886 points.
