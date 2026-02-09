# Text-intelligence-machine
Pearl 
#!/usr/bin/perl
use strict;
use warnings;

# ==========================================
# TEXT INTELLIGENCE ENGINE
# ==========================================

print "\n==============================\n";
print " TEXT INTELLIGENCE ENGINE\n";
print "==============================\n";
print "Enter a paragraph (end with blank line):\n\n";

my $input = "";
while (1) {
    my $line = <STDIN>;
    chomp $line;
    last if $line eq "";
    $input .= "$line ";
}

die "\nNo input detected.\n" if length($input) == 0;

# ------------------------------------------
# BASIC ANALYSIS
# ------------------------------------------

my @characters = split //, $input;
my @words      = split /\s+/, $input;
my @sentences  = split /[.!?]+/, $input;

my $char_count = scalar @characters;
my $word_count = scalar @words;
my $sent_count = scalar @sentences;

# ------------------------------------------
# CHARACTER FREQUENCY
# ------------------------------------------

my %char_freq;
foreach my $c (@characters) {
    next if $c =~ /\s/;
    $char_freq{lc($c)}++;
}

# ------------------------------------------
# WORD FREQUENCY
# ------------------------------------------

my %word_freq;
foreach my $w (@words) {
    $w = lc($w);
    $w =~ s/[^a-z]//g;
    next if length($w) < 2;
    $word_freq{$w}++;
}

# ------------------------------------------
# EMOTIONAL TONE DETECTION
# ------------------------------------------

my %emotion_words = (
    joy     => [qw(happy love joy smile hope light)],
    sadness => [qw(sad lonely pain loss cry dark)],
    anger   => [qw(angry hate rage fire destroy)],
    fear    => [qw(fear scared afraid death unknown)],
);

my %emotion_score;
foreach my $emotion (keys %emotion_words) {
    $emotion_score{$emotion} = 0;
    foreach my $ew (@{$emotion_words{$emotion}}) {
        $emotion_score{$emotion} += ($word_freq{$ew} // 0);
    }
}

# ------------------------------------------
# DOMINANT EMOTION
# ------------------------------------------

my $dominant_emotion = "neutral";
my $max_emotion = 0;

foreach my $e (keys %emotion_score) {
    if ($emotion_score{$e} > $max_emotion) {
        $max_emotion = $emotion_score{$e};
        $dominant_emotion = $e;
    }
}

# ------------------------------------------
# TEXT COMPLEXITY SCORE
# ------------------------------------------

my $avg_word_length = 0;
$avg_word_length += length($_) for @words;
$avg_word_length /= $word_count if $word_count;

my $complexity_score = sprintf("%.2f",
    ($char_count / ($word_count + 1)) *
    ($sent_count + 1) *
    ($avg_word_length / 3)
);

# ------------------------------------------
# GENERATE TEXT SIGNATURE
# ------------------------------------------

my $signature = "";
foreach my $k (sort keys %char_freq) {
    $signature .= chr(97 + ($char_freq{$k} % 26));
}
$signature = substr($signature, 0, 32);

# ------------------------------------------
# INSIGHT GENERATOR
# ------------------------------------------

sub generate_insight {
    my ($emotion, $complexity) = @_;

    if ($emotion eq "joy") {
        return "Text radiates optimism and forward motion.";
    }
    elsif ($emotion eq "sadness") {
        return "Text reflects introspection and emotional weight.";
    }
    elsif ($emotion eq "anger") {
        return "Text carries intensity and unresolved conflict.";
    }
    elsif ($emotion eq "fear") {
        return "Text is driven by uncertainty and existential tension.";
    }
    else {
        return ($complexity > 50)
            ? "Text is intellectually dense and abstract."
            : "Text is balanced and neutral in tone.";
    }
}

my $insight = generate_insight($dominant_emotion, $complexity_score);

# ------------------------------------------
# OUTPUT
# ------------------------------------------

print "\n========== ANALYSIS RESULT ==========\n";
print "Characters      : $char_count\n";
print "Words           : $word_count\n";
print "Sentences       : $sent_count\n";
print "Avg Word Length : " . sprintf("%.2f", $avg_word_length) . "\n";
print "Complexity Score: $complexity_score\n";

print "\nEmotion Scores:\n";
foreach my $e (keys %emotion_score) {
    print "  $e => $emotion_score{$e}\n";
}

print "\nDominant Emotion: $dominant_emotion\n";
print "Text Insight    : $insight\n";

print "\nText Signature:\n$signature\n";

print "\n=====================================\n";
print " End of Intelligence Processing\n";
print "=====================================\n";
