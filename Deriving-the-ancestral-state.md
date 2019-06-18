From the paper:
1. The ancestral genome was reconstructed using in group samples from four populations of collared flycatcher, four populations of pied flycatcher and one individual from each of the two out-group species, red-breasted flycatcher (F. parva) and snowy-browed flycatcher (F. hyperythra) (Burri et al., 2015). 
2. We only considered sites that had a minimum variant quality of 15 and 
3. minimum mean mapping quality of 20. In addition, we requested a 
4. minimum coverage of 39 per site in at least five individuals per population of the in-group species and one individual of each out-group species. 
5. The ancestral state was called when at least two of the three groups (in-group species, red-breasted flycatcher and snowy-browed flycatcher) were monomorphic for a given allele.

Is #3 a mean over all samples or over alla SNPs/sample. How does #4 work when they onyl have four of each in-group?

The information available for each SNP: GT:AD:DP:GQ:PGT:PID:PL.
GT = Genotype
AD = Allelic depths for the red and alt allele in the order listed
DP = Approximate read depth (reads with MG=255 or with bad mates are filtered)
GQ = Genotype quality
PGT = Physical phasing haplotype information, describing how the alternate alleles are phased in relation to one another
PID = Physical phasing ID information, where each unique ID within a given sample (but not across samples) connects records within a phasing group
PL = Normalized, Phred-scaled likelihoods for genotypes as defined in the VCF specification
