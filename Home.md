# 파일 정보 비교 프로그램 위키 페이지

## 소개
이 프로그램은 두 개의 파일을 비교하여 파일 크기, 블록 수, 수정 날짜, 수정 시간 등의 정보를 비교하는 프로그램입니다.

## 함수 설명
### filestat1()
- 파일 1의 정보를 가져오는 함수입니다.
### filestat2()
- 파일 2의 정보를 가져오는 함수입니다.
### filetime1()
- 파일 1의 수정 시간 정보를 가져오는 함수입니다.
### filetime2()
- 파일 2의 수정 시간 정보를 가져오는 함수입니다.
### sizecmp()
- 두 파일의 크기를 비교하는 함수입니다.
### blockcmp()
- 두 파일의 블록 수를 비교하는 함수입니다.
### datecmp()
- 두 파일의 수정 날짜를 비교하는 함수입니다.
### timecmp()
- 두 파일의 수정 시간을 비교하는 함수입니다.

## 기반 기술 조사

###stat() 함수
###기능: 파일의 상태 정보를 가져오는 함수로, 파일의 크기, 권한, 수정 시간 등 다양한 메타데이터를 얻을 수 있습니다.
###int stat(const char *pathname, struct stat *statbuf);

###localtime() 함수
###기능: 시간 정보를 가져와서 지역 시간(년, 월, 일, 시간, 분, 초)으로 변환해주는 함수입니다.
###struct tm *localtime(const time_t *timep);

###blockcmp() 함수
###기능: 두 파일의 블록 수를 비교하는 함수입니다.
###if((int)stat1.st_size > (int)stat2.st_size)
###   printf("text1 is bigger\n\n");
###         else{
###        if((int)stat1.st_size == (int)stat2.st_size)
###	{
###                printf("The two file sizes are the same\n\n");
###	}
###   	printf("text2 is bigger\n\n");
###
###        }
timecmp() 함수
기능: 두 파일의 수정 시간을 비교하는 함수입니다.
동작:
stat() 함수를 사용하여 파일의 수정 시간을 가져온 후, 이를 localtime() 함수를 사용하여 시간 정보로 변환합니다.
변환된 시간 정보를 비교하여 더 최신 파일을 출력합니다.