# Stubbing

This file contains examples on supported methods to for mocking.

All the methods use Mockito.

## Setup a mock

	val mock = mock(Database::class)

## Tell the stub to return an object

	val bob = Person("Bob", "Guy")
	When calling mock.getPerson() itReturns bob

## Tell the stub to throw an exception

	When calling mock.getPerson() itThrows RuntimeException("An exception")

## Tell the stub to execute an action when called

	var counter = 0
	When calling mock.getPerson() itAnswers {a -> counter++; alice}
	mock.getPerson()
	assertEquals(1, counter)
