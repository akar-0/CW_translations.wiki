       identification division.
       program-id. IsAgeDiverse.
       data division.
       local-storage section.
       01  a1                 pic 9(3) value 0.
       01  a2                 pic 9(3) value 0.
       01  a3                 pic 9(3) value 0.
       01  a4                 pic 9(3) value 0.
       01  a5                 pic 9(3) value 0.
       01  a6                 pic 9(3) value 0.
       01  a7                 pic 9(3) value 0.
       01  a8                 pic 9(3) value 0.
       01  a9                 pic 9(3) value 0.
       01  a0                 pic 9(3) value 0.
       01  a                  pic 9(3) value 0.
       linkage section.
       01  List.
           05 ListLength      pic 9(2).
           05 Developers      occurs 0 to 80 times
                              depending on ListLength
                              indexed by i.
              07 FirstName    pic a(9).
              07 LastName     pic x(2).
              07 Country      pic a(24).
              07 Continent    pic a(8).
              07 Age          pic 9(3).
              07 Language     pic a(10).
       01  result             pic 9.
       procedure division using List result.
          set result to 1
          perform varying i from i until i > ListLength
            move age(i) to a
            display a
            evaluate true
              when a >= 10 and a < 20  add 1 to a1
              when a >= 20 and a < 30  add 1 to a2
              when a >= 30 and a < 40  add 1 to a3
              when a >= 40 and a < 50  add 1 to a4
              when a >= 50 and a < 60  add 1 to a5
              when a >= 60 and a < 70  add 1 to a6
              when a >= 70 and a < 80  add 1 to a7
              when a >= 80 and a < 90  add 1 to a8
              when a >= 90 and a < 100 add 1 to a9
              when a >= 100            add 1 to a0
            end-evaluate
          end-perform
          if a0 = 0 then move 0 to result, goback end-if
          if a1 = 0 then move 0 to result, goback end-if
          if a2 = 0 then move 0 to result, goback end-if
          if a3 = 0 then move 0 to result, goback end-if
          if a4 = 0 then move 0 to result, goback end-if
          if a5 = 0 then move 0 to result, goback end-if
          if a6 = 0 then move 0 to result, goback end-if
          if a7 = 0 then move 0 to result, goback end-if
          if a8 = 0 then move 0 to result, goback end-if
          if a9 = 0 then move 0 to result, goback end-if
          goback.
       end program IsAgeDiverse.
