public class EligibilityRulesEngine {
    public static Boolean isEligible(
        Decimal score,
        Decimal minimumScore
    ) {
        return score != null &&
               minimumScore != null &&
               score >= minimumScore;
    }
}

seatIntakeGuard

public class SeatIntakeGuard {
    public static Boolean hasAvailableSeats(
        Integer totalSeats,
        Integer admittedStudents
    ) {
        if (totalSeats == null || admittedStudents == null) {
            return false;
        }

        return admittedStudents < totalSeats;
    }
}

MeritListGenerator

public class MeritListGenerator {
    public static List<Decimal> generateMeritList(
        List<Decimal> scores
    ) {
        List<Decimal> meritList = new List<Decimal>();
        meritList.addAll(scores);
        meritList.sort();

        List<Decimal> descendingList = new List<Decimal>();

        for (Integer i = meritList.size() - 1; i >= 0; i--) {
            descendingList.add(meritList[i]);
        }

        return descendingList;


        public class AdmissionOfferLetter {
    public String applicantName { get; set; }
    public String programmeName { get; set; }
    public Decimal feeAmount { get; set; }
    public Decimal scholarshipAmount { get; set; }

    public AdmissionOfferLetter() {
        applicantName = 'Student';
        programmeName = 'BTech';
        feeAmount = 100000;
        scholarshipAmount = 10000;
    }
}


@IsTest
private class CampusConnectTest {

    @IsTest
    static void testEligibility() {
        System.assertEquals(
            true,
            EligibilityRulesEngine.isEligible(85, 60)
        );

        System.assertEquals(
            false,
            EligibilityRulesEngine.isEligible(40, 60)
        );
    }

    @IsTest
    static void testSeatIntake() {
        System.assertEquals(
            true,
            SeatIntakeGuard.hasAvailableSeats(100, 50)
        );

        System.assertEquals(
            false,
            SeatIntakeGuard.hasAvailableSeats(100, 100)
        );
    }

    @IsTest
    static void testMeritList() {
        List<Decimal> scores = new List<Decimal>{60, 90, 75};

        List<Decimal> result =
            MeritListGenerator.generateMeritList(scores);

        System.assertEquals(90, result[0]);
        System.assertEquals(75, result[1]);
        System.assertEquals(60, result[2]);
    }
}
    }
}

